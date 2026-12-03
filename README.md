# EXPERIMENT 5

# AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL

## AIM

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## REQUIREMENTS

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

---

## PART A – ACCESS AWS CLOUDTRAIL

### Step 1: Login to AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. In the AWS search bar, type CloudTrail.
4. Select AWS CloudTrail.
5. Open the CloudTrail dashboard.

**Screenshot 1: AWS CloudTrail Dashboard**

<img width="1920" height="1092" alt="image" src="https://github.com/user-attachments/assets/9f83ef83-ebbf-420a-aa0e-acee71b82b42" />



### Step 2: Open Event History

1. In the CloudTrail navigation menu, select Event History.
2. CloudTrail displays recent AWS activities.
3. Review the available events.

The Event History page displays:

- Event Time
- Username
- Event Name
- Event Source
- Resource Type
- Resource Name

**Screenshot 2: CloudTrail Event History**

<img width="1920" height="1092" alt="image" src="https://github.com/user-attachments/assets/468e252a-86ca-4eb6-ad00-06d966f6a930" />


---

## PART B – ANALYZE A CLOUDTRAIL EVENT

### Step 3: Select an Event

1. From the Event History list, select an S3-related event.
2. Select the Event Name filter.
3. Search for `CreateBucket`.
4. Select the latest CreateBucket event.
5. Open its details.

### Step 4: Analyze the CreateBucket Event

The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

**Observation:**

| Parameter | Observation |
|---|---|
| Event Time | November 21, 2026, 10:49:34 (UTC+05:30) |
| User Name | a408e428-9051-70b1-29ef-10075bf02323 |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | ap-southeast-2 |
| Read-only | false |
| Error Code | - |
| Activity | S3 bucket creation |
| Resource Name | student-cloud-storage-00001 |

**Screenshot 3: CreateBucket Event Details**

<img width="1046" height="508" alt="image" src="https://github.com/user-attachments/assets/e5638991-7c3e-451e-a8a4-21e2378b34e5" />

---

## PART C – IDENTIFY ANOTHER CLOUDTRAIL EVENT

### Step 5: Select Another Event

1. Return to CloudTrail → Event History.
2. Select the Event Name filter.
3. Search for `AutomatedDefaultVpcCreation`.
4. Open the available event to view its details.

### Step 6: Analyze the Second Event

The AutomatedDefaultVpcCreation event is associated with Amazon EC2 and indicates automated default VPC creation.

**Observation:**

| Parameter | Observation |
|---|---|
| Event Time | November 5, 2026, 13:53:57 (UTC+05:30) |
| User Name | - |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | ap-southeast-2 |
| Read-only | false |
| Error Code | - |
| Activity | Automated default VPC creation |

**Screenshot 4: Second CloudTrail Event Details**

<img width="1041" height="510" alt="image" src="https://github.com/user-attachments/assets/c5ea4d37-5439-4cfd-a1b6-c7edc1e315e1" />


---

## PART D – COMPARE THE EVENTS

### Step 7: Prepare the Audit Comparison

The two CloudTrail events are compared based on their event time, username, event name, event source, AWS Region, read-only status, error code, and activity.

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | Nov 21, 2026, 10:49:34 | Nov 5, 2026, 13:53:57 |
| User Name | a408e428-9051-70b1-29ef-10075bf02323 | - |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | ap-southeast-2 | ap-southeast-2 |
| Read-only | false | false |
| Error Code | - | - |
| Activity | S3 bucket creation | Automated VPC creation |

---

## PART E – SECURITY AUDIT ANALYSIS

### Step 8: Identify Who, What, When and Where

**Event 1 – CreateBucket**

- **WHO:** AWS identity associated with username `a408e428-9051-70b1-29ef-10075bf02323`.
- **WHAT:** S3 bucket creation operation.
- **WHEN:** November 21, 2026, at 10:49:34.
- **WHERE:** Asia Pacific (Sydney), ap-southeast-2.
- **RESULT:** No error code was reported.

**Event 2 – AutomatedDefaultVpcCreation**

- **WHO:** Username is not specified. The event record indicates that the activity was invoked by `ec2.amazonaws.com`.
- **WHAT:** Automated default VPC creation.
- **WHEN:** November 5, 2026, at 13:53:57.
- **WHERE:** Asia Pacific (Sydney), ap-southeast-2.
- **RESULT:** No error code was reported.

### Step 9: Prepare the Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| Nov 21, 2026, 10:49:34 | a408e428-9051-70b1-29ef-10075bf02323 | CreateBucket | Amazon S3 | ap-southeast-2 | false | No error reported | S3 bucket creation |
| Nov 5, 2026, 13:53:57 | - | AutomatedDefaultVpcCreation | Amazon EC2 | ap-southeast-2 | false | No error reported | Automated VPC creation |


---

## RESULT

Thus, the cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status. The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
