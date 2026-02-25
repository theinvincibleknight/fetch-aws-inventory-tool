## Overview

We have **two Python scripts** that work together:
1. **fetch_aws_services.py** - Discovers which AWS services you're using
2. **aws_inventory_dynamic.py** - Collects detailed information about those services

---

## Script 1: fetch_aws_services.py

### What does it do?
This script asks AWS "What services have I been using in the last 90 days?" and saves the list to a text file.

### Step-by-Step Explanation

#### 1. Import Libraries
```python
import boto3
import logging
from datetime import datetime, timedelta
```
- **boto3**: This is the AWS SDK for Python. It lets us talk to AWS services.
- **logging**: Helps us print messages to the screen (like "Starting...", "Done!", etc.)
- **datetime**: Helps us work with dates and times

#### 2. Get Account Information
```python
def get_account_info():
    sts = boto3.client('sts')
    account_id = sts.get_caller_identity()['Account']
```
- **STS** (Security Token Service) tells us "Who am I?" in AWS
- We get the **account number** (like 123456789012)
- We also try to get the **account name** (like "production-account")

#### 3. Fetch Services from Cost Explorer
```python
def fetch_services_from_cost_explorer():
    ce = boto3.client('ce', region_name='us-east-1')
    
    end_date = datetime.now().date()
    start_date = end_date - timedelta(days=90)
```
- **Cost Explorer** is an AWS service that tracks what you're spending money on
- We look at the **last 90 days** of billing data
- If you used a service (even if it's free tier), it shows up in Cost Explorer

```python
response = ce.get_cost_and_usage(
    TimePeriod={'Start': start_date, 'End': end_date},
    Granularity='MONTHLY',
    Metrics=['UnblendedCost'],
    GroupBy=[{'Type': 'DIMENSION', 'Key': 'SERVICE'}]
)
```
- We ask: "Show me costs grouped by SERVICE"
- This gives us a list of all services we've used

#### 4. Save to File
```python
def save_services_to_file(services, account_id, account_name):
    with open('aws_services.txt', 'w') as f:
        f.write(f"# AWS Account: {account_id}\n")
        f.write(f"# Account Name: {account_name}\n")
        for service in services:
            f.write(f"{service}\n")
```
- Opens a file called `aws_services.txt`
- Writes account info at the top (as comments starting with #)
- Writes each service name on a new line

**Output Example:**
```
# AWS Account: 123456789012
# Account Name: production-account
# Generated: 2026-02-25 14:30:00
# Total Services: 35

AWS Lambda
Amazon Elastic Compute Cloud - Compute
Amazon Simple Storage Service
...
```

---

## Script 2: aws_inventory_dynamic.py

### What does it do?
This is the main script that collects detailed information about all your AWS resources and saves them to an Excel file.

### Step-by-Step Explanation

#### 1. Import Libraries
```python
import boto3
import pandas as pd
from datetime import datetime
import logging
import os
```
- **boto3**: Talk to AWS
- **pandas**: Work with data tables (like Excel)
- **datetime**: Handle dates and times
- **logging**: Print status messages
- **os**: Check if files exist

#### 2. Service Name Mapping
```python
SERVICE_NAME_MAPPING = {
    'Amazon Elastic Compute Cloud - Compute': 'ec2',
    'AWS Lambda': 'lambda',
    'Amazon Simple Storage Service': 's3',
    ...
}
```
- **Why do we need this?**
  - Cost Explorer calls it "Amazon Elastic Compute Cloud - Compute"
  - But our code calls it "ec2"
  - This dictionary translates between the two

#### 3. Helper Functions

##### Get Account Info
```python
def get_account_info():
    sts = boto3.client('sts')
    account_id = sts.get_caller_identity()['Account']
```
- Same as Script 1 - gets account number and name

##### Safe Datetime Convert
```python
def safe_datetime_convert(dt_value):
    if hasattr(dt_value, 'strftime'):
        if hasattr(dt_value, 'tzinfo') and dt_value.tzinfo is not None:
            dt_value = dt_value.replace(tzinfo=None)
        return dt_value.strftime('%Y-%m-%d %H:%M:%S')
```
- **Problem**: AWS returns dates with timezone info, Excel doesn't like that
- **Solution**: Convert dates to simple strings like "2026-02-25 14:30:00"

##### Load Services from File
```python
def load_services_from_file(filename='aws_services.txt'):
    if not os.path.exists(filename):
        logger.warning(f"{filename} not found.")
        return None
    
    with open(filename, 'r') as f:
        services = [line.strip() for line in f if line.strip()]
```
- Checks if `aws_services.txt` exists
- Reads all service names from the file
- Skips empty lines and comment lines

#### 4. Fetch Functions (The Core Logic)

Each AWS service has its own fetch function. Let's look at EC2 as an example:

```python
def fetch_ec2_instances(session, regions):
    logger.info("Fetching EC2 instances...")
    all_instances = []
    serial_number = 1
    
    for region in regions:
        try:
            ec2 = session.client('ec2', region_name=region)
            response = ec2.describe_instances()
```

**Breaking it down:**
1. **Create empty list**: `all_instances = []` - This will hold all our EC2 data
2. **Serial number**: `serial_number = 1` - For numbering rows (1, 2, 3...)
3. **Loop through regions**: AWS has multiple regions (us-east-1, eu-west-1, etc.)
4. **Create EC2 client**: `ec2 = session.client('ec2', region_name=region)`
5. **Call AWS API**: `response = ec2.describe_instances()` - "Give me all EC2 instances"

```python
for reservation in response['Reservations']:
    for instance in reservation['Instances']:
        volume_ids = [bdm['Ebs']['VolumeId'] for bdm in instance.get('BlockDeviceMappings', []) if 'Ebs' in bdm]
        tags = {tag['Key']: tag['Value'] for tag in instance.get('Tags', [])}
        
        all_instances.append({
            'Sr. No': serial_number,
            'InstanceId': instance['InstanceId'],
            'InstanceName': tags.get('Name', 'N/A'),
            'InstanceState': instance['State']['Name'],
            'InstanceType': instance['InstanceType'],
            ...
        })
        serial_number += 1
```

**What's happening:**
1. **Loop through instances**: AWS returns instances in a nested structure
2. **Extract volume IDs**: Get list of attached disk volumes
3. **Extract tags**: Tags are like labels (Name, Environment, etc.)
4. **Create a dictionary**: Each instance becomes a row with columns
5. **Append to list**: Add this instance to our collection
6. **Increment serial number**: Next instance gets number 2, then 3, etc.

##### Pagination (Important!)

Some services have LOTS of resources. AWS doesn't return them all at once.

**Without Pagination (BAD):**
```python
response = ssm.describe_parameters()  # Only gets first 50!
```

**With Pagination (GOOD):**
```python
paginator = ssm.get_paginator('describe_parameters')
page_iterator = paginator.paginate(
    PaginationConfig={
        'MaxItems': None,  # Get ALL items
        'PageSize': 50     # Fetch 50 at a time
    }
)

for page in page_iterator:
    for param in page['Parameters']:
        # Process each parameter
```

**Think of it like reading a book:**
- Without pagination: You only read page 1
- With pagination: You read page 1, then page 2, then page 3... until the end

#### 5. Main Execution Flow

```python
def main():
    # Step 1: Load services from file
    services_from_file = load_services_from_file()
    
    # Step 2: Initialize AWS session
    session = boto3.Session()
    
    # Step 3: Get all AWS regions
    ec2 = session.client('ec2', region_name='us-east-1')
    regions = [region['RegionName'] for region in ec2.describe_regions()['Regions']]
    
    # Step 4: Determine which services to fetch
    services_to_fetch = set()
    if services_from_file:
        for service in services_from_file:
            mapped = map_service_to_fetcher(service)
            if mapped:
                services_to_fetch.add(mapped)
    
    # Always fetch core services
    core_services = {'ec2', 'vpc', 'subnets', 'security_groups', 's3', 'iam'}
    services_to_fetch.update(core_services)
    
    # Step 5: Collect data
    data_to_export = {}
    
    if 'ec2' in services_to_fetch:
        data_to_export['EC2_Instances'] = fetch_ec2_instances(session, regions)
    
    if 's3' in services_to_fetch:
        data_to_export['S3'] = fetch_s3_buckets(session)
    
    # ... and so on for each service
    
    # Step 6: Get account info and create filename
    account_id, account_name = get_account_info()
    output_filename = f"AWS_Inventory_{account_name}_{datetime.now().strftime('%Y%m%d_%H%M%S')}.xlsx"
    
    # Step 7: Export to Excel
    export_to_excel(data_to_export, output_filename)
```

**Flow Summary:**
1. Read `aws_services.txt` to see what services we have
2. Connect to AWS
3. Get list of all AWS regions (17 regions worldwide)
4. Figure out which services to fetch
5. Call fetch function for each service
6. Get account info for filename
7. Export everything to Excel

#### 6. Export to Excel

```python
def export_to_excel(data_dict, filename):
    with pd.ExcelWriter(filename, engine='openpyxl') as writer:
        for sheet_name, data in data_dict.items():
            if data:
                df = pd.DataFrame(data)
                df.to_excel(writer, sheet_name=sheet_name[:31], index=False)
```

**What's happening:**
1. **Create Excel writer**: Opens a new Excel file
2. **Loop through services**: Each service gets its own sheet
3. **Convert to DataFrame**: pandas converts our list of dictionaries to a table
4. **Write to Excel**: Each service becomes a separate sheet
5. **Sheet name limit**: Excel sheet names can only be 31 characters

**Result:**
- One Excel file with 50+ sheets
- Each sheet has one service (EC2_Instances, S3, Lambda, etc.)
- Each row is one resource
- Each column is one property (Name, Region, Type, etc.)

---

## How They Work Together

### Workflow Diagram

```
┌─────────────────────────────────────┐
│  Step 1: fetch_aws_services.py      │
│                                     │
│  1. Connect to AWS Cost Explorer    │
│  2. Get list of services used       │
│  3. Save to aws_services.txt        │
└──────────────┬──────────────────────┘
               │
               │ Creates
               ▼
┌─────────────────────────────────────┐
│  aws_services.txt                   │
│                                     │
│  # AWS Account: 123456789012        │
│  # Account Name: production         │
│  AWS Lambda                         │
│  Amazon EC2                         │
│  Amazon S3                          │
│  ...                                │
└──────────────┬──────────────────────┘
               │
               │ Read by
               ▼
┌─────────────────────────────────────┐
│  Step 2: aws_inventory_dynamic.py   │
│                                     │
│  1. Read aws_services.txt           │
│  2. Map service names               │
│  3. Call fetch functions            │
│  4. Collect data from all regions   │
│  5. Export to Excel                 │
└──────────────┬──────────────────────┘
               │
               │ Creates
               ▼
┌─────────────────────────────────────┐
│  AWS_Inventory_production_...xlsx   │
│                                     │
│  Sheet 1: EC2_Instances             │
│  Sheet 2: S3                        │
│  Sheet 3: Lambda                    │
│  Sheet 4: RDS                       │
│  ... (50+ sheets)                   │
└─────────────────────────────────────┘
```

---

## Key Concepts for Beginners

### 1. What is boto3?
- **boto3** is the official AWS SDK (Software Development Kit) for Python
- It lets you control AWS services using Python code
- Instead of clicking in the AWS Console, you write code

### 2. What is a Session?
```python
session = boto3.Session()
```
- A **session** stores your AWS credentials (who you are)
- It's like logging into AWS
- You create one session and use it for all API calls

### 3. What is a Client?
```python
ec2 = session.client('ec2', region_name='us-east-1')
```
- A **client** is a connection to a specific AWS service in a specific region
- Think of it like opening a specific app on your phone
- You need different clients for EC2, S3, Lambda, etc.

### 4. What is an API Call?
```python
response = ec2.describe_instances()
```
- An **API call** is asking AWS for information
- It's like asking a question: "What EC2 instances do I have?"
- AWS sends back a **response** with the answer

### 5. What is a Dictionary?
```python
instance_data = {
    'InstanceId': 'i-1234567890abcdef0',
    'InstanceName': 'web-server',
    'InstanceType': 't2.micro'
}
```
- A **dictionary** is like a table with keys and values
- Keys are column names (InstanceId, InstanceName)
- Values are the actual data ('i-123...', 'web-server')

### 6. What is a List?
```python
all_instances = [instance1, instance2, instance3]
```
- A **list** is a collection of items
- Think of it like a shopping list
- We collect all instances in a list, then export to Excel

### 7. What is a Loop?
```python
for region in regions:
    # Do something for each region
```
- A **loop** repeats code multiple times
- We loop through regions: us-east-1, eu-west-1, ap-south-1, etc.
- For each region, we fetch resources

### 8. What is Error Handling?
```python
try:
    ec2 = session.client('ec2', region_name=region)
    response = ec2.describe_instances()
except Exception as e:
    logger.error(f"Error: {e}")
```
- **try/except** catches errors so the script doesn't crash
- If one region fails, we log the error and continue
- This way, one failure doesn't stop the entire script

---

### Q: Why do we scan all regions?
**A:** Your resources might be in different regions. For example:
- EC2 instances in us-east-1 (Virginia)
- S3 buckets in eu-west-1 (Ireland)
- Lambda functions in ap-south-1 (Mumbai)

We scan all 17 regions to find everything.

### Q: Why does it take 10-20 minutes?
**A:** Because we're:
- Scanning 17 regions
- Fetching 50+ different services
- Making hundreds of API calls
- Processing thousands of resources

### Q: What if I don't have a service?
**A:** No problem! The script checks if resources exist:
```python
if data:  # Only export if we found something
    df.to_excel(writer, sheet_name=sheet_name)
```
Empty services are skipped.

### Q: Can I add a new service?
**A:** Yes! Follow these steps:
1. Add to `SERVICE_NAME_MAPPING`
2. Create a `fetch_newservice()` function
3. Add to main execution: `if 'newservice' in services_to_fetch:`

---

## Example: Following One EC2 Instance Through the Code

Let's trace how one EC2 instance becomes a row in Excel:

1. **AWS has the instance:**
   - Instance ID: i-1234567890abcdef0
   - Name: web-server
   - Type: t2.micro
   - Region: us-east-1

2. **fetch_ec2_instances() is called:**
   ```python
   response = ec2.describe_instances()
   ```
   AWS returns JSON data with all instance details

3. **We extract the data:**
   ```python
   all_instances.append({
       'Sr. No': 1,
       'InstanceId': 'i-1234567890abcdef0',
       'InstanceName': 'web-server',
       'InstanceType': 't2.micro',
       'Region': 'us-east-1'
   })
   ```

4. **Function returns the list:**
   ```python
   return all_instances  # Returns list with all instances
   ```

5. **Main adds to export dictionary:**
   ```python
   data_to_export['EC2_Instances'] = fetch_ec2_instances(session, regions)
   ```

6. **Export to Excel:**
   ```python
   df = pd.DataFrame(data)  # Convert list to table
   df.to_excel(writer, sheet_name='EC2_Instances')
   ```

7. **Result in Excel:**
   ```
   Sheet: EC2_Instances
   
   | Sr. No | InstanceId              | InstanceName | InstanceType | Region     |
   |--------|-------------------------|--------------|--------------|------------|
   | 1      | i-1234567890abcdef0     | web-server   | t2.micro     | us-east-1  |
   ```

---

## Summary

**Script 1 (fetch_aws_services.py):**
- Asks AWS: "What services am I using?"
- Saves list to `aws_services.txt`
- Takes 10-30 seconds

**Script 2 (aws_inventory_dynamic.py):**
- Reads the service list
- For each service, calls AWS API to get details
- Scans all regions
- Exports everything to Excel
- Takes 10-20 minutes

**Result:**
- One Excel file with complete AWS inventory
- 50+ sheets, one per service
- Thousands of resources documented
- Account name in filename for easy identification

---

## Tips for Understanding the Code

1. **Start with main()** - This is where execution begins
2. **Follow one service** - Pick EC2 and trace it through the code
3. **Read the comments** - They explain what each section does
4. **Run with logging** - Watch the console output to see progress
5. **Check the Excel output** - See the final result
6. **Experiment** - Try modifying one fetch function to learn

---

## Next Steps

Once you understand this code, you can:
- Add new AWS services
- Customize what data to collect
- Change the Excel format
- Add filtering or sorting
- Create reports or dashboards
- Automate with scheduled runs

Happy coding! 🚀
