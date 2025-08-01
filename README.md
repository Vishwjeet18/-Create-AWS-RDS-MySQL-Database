# -Create-AWS-RDS-MySQL-Database



### **🛠️ Prerequisites**

* AWS account
* IAM user with RDS permissions
* Region selected (like `us-east-1`)

---

### ✅ **1. Open RDS Console**

* Go to: [https://console.aws.amazon.com/rds](https://console.aws.amazon.com/rds)
* Click **“Create database”**

---

### ✅ **2. Choose Database Creation Method**

* **Select:** `Standard Create`

---

### ✅ **3. Engine Options**

* Choose **MySQL**
* Engine version: You can select latest or a stable one (like 8.0.x)

---

### ✅ **4. Template**

* Choose **Free tier** *(if eligible)* or **Dev/Test**

---

### ✅ **5. Settings**

| Field                  | Example Value |
| ---------------------- | ------------- |
| DB instance identifier | `mydatabase`  |
| Master username        | `admin`       |
| Master password        | `Admin12345`  |
| Confirm password       | `Admin12345`  |

---

### ✅ **6. DB Instance Size (Free Tier)**

| Field             | Value                   |
| ----------------- | ----------------------- |
| DB instance class | `db.t3.micro`           |
| Storage type      | `General Purpose (SSD)` |
| Allocated storage | `20 GB` (default)       |

---

### ✅ **7. Connectivity**

* **Virtual Private Cloud (VPC):** Choose default or custom VPC
* **Public access:** ✅ `Yes` *(if you want to connect from EC2 or your laptop)*
* **VPC security group:** Choose existing or create new

  * Allow **port 3306 (MySQL)**

---

### ✅ **8. Additional Settings**

* Initial DB name (optional): `mydb`
* Leave other settings as default

---

### ✅ **9. Click “Create Database”**

* It will take **5–10 minutes** to create

---

### ✅ **10. After Creation**

1. Go to **Databases** → Click your DB
2. Copy **Endpoint** (like `mydb.xxxxxxxxx.us-east-1.rds.amazonaws.com`)
3. Port: **3306**

---

## 🧪 Test Connection

You can test using:

* **MySQL Workbench**
* **Sqlcetron**
* **EC2 terminal:**

```bash
mysql -h your-endpoint.rds.amazonaws.com -u admin -p
```

---

## 🔐 Make Sure:

* RDS Security Group allows **inbound rule for port 3306**
* If connecting from local PC, add your IP in **security group**

---

