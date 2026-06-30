# AWS EC2 Lab: Launch, Monitor, and Manage Your Instance

A complete step-by-step guide for the AWS Academy EC2 lab covering instance launch, monitoring, security group updates, resizing, and protection features.

---

## Table of Contents

1. [Task 1: Launch Your Amazon EC2 Instance](#task-1-launch-your-amazon-ec2-instance)
2. [Task 2: Monitor Your Instance](#task-2-monitor-your-instance)
3. [Task 3: Update Security Group](#task-3-update-security-group)
4. [Task 4: Resize Your Instance](#task-4-resize-your-instance)
5. [Task 5: Explore EC2 Limits](#task-5-explore-ec2-limits)
6. [Task 6: Test Stop Protection](#task-6-test-stop-protection)
7. [End Lab](#end-lab)

---

## Task 1: Launch Your Amazon EC2 Instance

### Step 1: Open the EC2 Service

- From the AWS Console, choose **Services**.
- Select **EC2**.
- Make sure the **Region** is set to **N. Virginia (us-east-1)**.

### Step 2: Create a New Instance

Click **Launch Instance**.

![Launch Instance - Name and Tags, AMI](images/Screenshot%202026-06-30%20040354.png)

### Step 3: Name and Tags

In the **Name** field, enter:

```
Web Server
```

### Step 4: Application and OS Images (AMI)

Keep the default selections:

- **Amazon Linux**
- **Amazon Linux 2023 AMI**

### Step 5: Instance Type

Select:

```
t2.micro
```

![Instance Type and Key Pair](images/Screenshot%202026-06-30%20040404.png)

### Step 6: Key Pair

In the **Key pair name** field, select:

```
vockey
```

### Step 7: Network Settings

Click **Edit**, then configure:

- **VPC**: `Lab VPC`
- **Subnet**: `PublicSubnet1` (leave as default)
- **Auto-assign Public IP**: Leave enabled (default)

![Network Settings - VPC, Subnet, Security Group](images/Screenshot%202026-06-30%20040415.png)

### Step 8: Create a Security Group

Select **Create Security Group** and fill in:

- **Security group name**: `Web Server security group`
- **Description**: `Security group for my web server`

Then scroll down to **Inbound Rules** and delete the existing SSH rule so it becomes:

```
No Inbound Rules
```

![Security Group - No Inbound Rules](images/Screenshot%202026-06-30%20040445.png)

### Step 9: Configure Storage

Leave the default settings:

```
8 GiB
```

### Step 10: Advanced Details

Click **Advanced Details**.

#### Termination Protection

Set it to:

```
Enable
```

#### User Data

At the bottom of the page, paste the following script:

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello From Your Web Server!</h1></html>' > /var/www/html/index.html
```

### Step 11: Launch

Click **Launch Instance**.

After the success message appears, click **View All Instances**.

![Instances List - Web Server Initializing](images/Screenshot%202026-06-30%20040902.png)

### Step 12: Wait for the Instance

Wait until the instance state becomes:

```
Running
```

and the status checks show:

```
2/2 Passed
```

---

## Task 2: Monitor Your Instance

Select the instance named **Web Server**.

### 1. Status Checks

Open the **Status Checks** tab and confirm that:

- **System Reachability**: Passed
- **Instance Reachability**: Passed

![Status Checks - 2/2 Passed](images/Screenshot%202026-06-30%20041047.png)

### 2. Monitoring

Open the **Monitoring** tab and review the instance graphs.

### 3. System Log

From the top of the page, navigate to:

```
Actions → Monitor and troubleshoot → Get system log
```

Review the log, then click **Cancel**.

![System Log](images/Screenshot%202026-06-30%20041227.png)

### 4. Instance Screenshot

Navigate to:

```
Actions → Monitor and troubleshoot → Get instance screenshot
```

View the screenshot, then click **Cancel**.

![Instance Screenshot](images/Screenshot%202026-06-30%20041305.png)

---

## Task 3: Update Security Group

### 1. Copy the Public IP

From the **Details** tab, copy the **Public IPv4 Address**.

![Details - Public IPv4 Address](images/Screenshot%202026-06-30%20041413.png)

### 2. Test in Browser

Open a new browser tab, paste the IP address, and press **Enter**.

You will notice that the site is not reachable.

![Browser - Site Can't Be Reached](images/Screenshot%202026-06-30%20041510.png)

### 3. Return to EC2

From the left menu, go to **Security Groups** and select:

```
Web Server security group
```

### 4. Edit Inbound Rules

Open **Inbound Rules** → **Edit Inbound Rules** → **Add Rule**.

Add the following rule:

- **Type**: `HTTP`
- **Source**: `Anywhere-IPv4`

Then click **Save Rules**.

![Security Group - Inbound Rules with HTTP](images/Screenshot%202026-06-30%20042037.png)

### 5. Refresh the Browser

Go back to the browser and **Refresh** the page.

You should now see:

```
Hello From Your Web Server!
```

![Browser - HTTP Access](images/Screenshot%202026-06-30%20041755.png)

---

## Task 4: Resize Your Instance

### 1. Stop the Instance

Navigate to:

```
Instances → Select Web Server → Instance State → Stop Instance → Stop
```

Wait until the instance state becomes:

```
Stopped
```

![Instance Stopped Successfully](images/Screenshot%202026-06-30%20042122.png)

### 2. Change Instance Type

Navigate to:

```
Actions → Instance Settings → Change Instance Type
```

Select:

```
t2.small
```

Then click **Apply**.

![Actions Menu - Change Instance Type](images/Screenshot%202026-06-30%20042317.png)

![Instance Type Changed to t2.small](images/Screenshot%202026-06-30%20042945.png)

### 3. Enable Stop Protection

Navigate to:

```
Actions → Instance Settings → Change Stop Protection
```

Select **Enable**, then click **Save**.

![Change Stop Protection - Enable](images/Screenshot%202026-06-30%20042733.png)

### 4. Expand the EBS Volume

Open the **Storage** tab, click on the **Volume ID**, select the volume, then:

```
Actions → Modify Volume
```

Change the size from:

```
8
```

to:

```
10
```

Click **Modify**, then confirm again.

![Modify Volume - Size 10 GiB](images/Screenshot%202026-06-30%20043054.png)

![Volume List - 10 GiB](images/Screenshot%202026-06-30%20043114.png)

### 5. Start the Instance

Go back to **Instances**, select **Web Server**, then:

```
Instance State → Start Instance
```

![Instance Started Successfully](images/Screenshot%202026-06-30%20043143.png)

---

## Task 5: Explore EC2 Limits

Open **Service Quotas**, then:

```
AWS Services → Amazon EC2
```

In the search box, type:

```
running on-demand
```

View the results.

![Service Quotas - Running On-Demand](images/Screenshot%202026-06-30%20043542.png)

---

## Task 6: Test Stop Protection

Go back to:

```
EC2 → Instances
```

Select **Web Server**, then:

```
Instance State → Stop Instance → Stop
```

A failure message will appear because **Stop Protection** is enabled.

![Failed to Stop - Stop Protection Enabled](images/Screenshot%202026-06-30%20043622.png)

### Disable Stop Protection

Navigate to:

```
Actions → Instance Settings → Change Stop Protection
```

Uncheck **Enable**, then click **Save**.

![Change Stop Protection - Disable](images/Screenshot%202026-06-30%20043653.png)

### Stop the Instance Again

Once more, navigate to:

```
Instance State → Stop Instance → Stop
```

The instance will stop successfully.

![Instance Stopping Successfully](images/Screenshot%202026-06-30%20043716.png)

---

## End Lab

1. Click **Submit**.
2. Choose **Yes**.
3. Wait for the **Grades** to appear.
4. After finishing, click **End Lab** then **Yes** to end the session.

![Lab Complete - Grades 25/25](images/Screenshot%202026-06-30%20044226.png)

---

## Full Score

| Task | Description | Score |
|------|-------------|-------|
| Task 1 | EC2 instance created correctly | 5/5 |
| Task 2 | Get system log requested | 5/5 |
| Task 3 | Security group updated | 5/5 |
| Task 4 | EC2 instance updated | 5/5 |
| Task 6 | Instance stopped on second try | 5/5 |
| **Total** | | **25/25** |

---

*Lab completed successfully!*