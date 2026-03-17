# 🚀 Arquitectura de Alta Disponibilidad en AWS (ECS + ALB + Auto Scaling + SNS)

## 📌 Descripción General
This project demonstrates how to design and deploy a **highly available (HA) architecture** on AWS using ECS (Fargate), combined with **auto scaling and email notifications** for operational visibility.

The solution ensures **fault tolerance, scalability, and real-time alerting**.

---

## 🧱 Arquitectura

<p align="center">
  <img src="architecture.png" alt="Arquitectura HA en AWS" width="700"/>
</p>
---

## 🎯 Principios de Alta Disponibilidad

- Multi-AZ deployment  
- Load balancing across healthy targets  
- Self-healing containers  
- Auto scaling based on demand  
- Monitoring and alerting  

---

## 🛠️ Servicios Utilizados

- Amazon ECS (Fargate)
- Application Load Balancer (ALB)
- Amazon VPC
- Auto Scaling
- Amazon CloudWatch
- Amazon SNS
- AWS IAM

---

## ⚙️ Configuración Paso a Paso (AWS Console)

### 1️⃣ Crear VPC

1. Go to **VPC Dashboard**
2. Click **Create VPC**
3. CIDR: `10.0.0.0/16`
4. Create:
   - 2 Public Subnets (different AZs)
5. Attach Internet Gateway
6. Add route `0.0.0.0/0`

---

### 2️⃣ Crear Cluster ECS

1. Go to **ECS Console**
2. Click **Create Cluster**
3. Select **Fargate**
4. Create

---

### 3️⃣ Crear Task Definition

1. Go to **Task Definitions**
2. Create new (Fargate)
3. Container:
   - Image: `nginx`
   - Port: 80

---

### 4️⃣ Crear ALB

1. Go to **EC2 → Load Balancers**
2. Create **Application Load Balancer**
3. Select both AZs
4. Create Target Group (IP, port 80)

---

### 5️⃣ Crear Servicio ECS

1. Go to ECS Cluster
2. Create Service
3. Set:
   - Desired tasks: **2**
   - Multi-AZ
4. Attach ALB

---

### 6️⃣ Configurar Auto Scaling

1. Open ECS Service
2. Configure:
   - Min: 2
   - Max: 5
3. Policy:
   - CPU 70%

---

## 📡 Configuración de Notificaciones (SNS Email)

### 7️⃣ Crear SNS Topic

1. Go to **SNS Console**
2. Click **Create Topic**
3. Type: Standard
4. Name: `ecs-alerts`

---

### 8️⃣ Suscribirse por Email

1. Open topic
2. Click **Create Subscription**
3. Protocol: Email
4. Enter your email
5. Confirm subscription from inbox

---

### 9️⃣ Crear Alarma en CloudWatch

1. Go to **CloudWatch**
2. Click **Alarms → Create Alarm**
3. Select metric:
   - ECS → CPU Utilization
4. Configure:
   - Threshold: >70%
5. Action:
   - Send notification to SNS topic

---

## 🧪 Pruebas

### 🔹 Test de HA

- Stop a task → new task starts automatically

### 🔹 Test de escalamiento

- Generate load → tasks increase

### 🔹 Test de notificación

- Trigger alarm → email received

---

## 📊 Monitoreo

- CloudWatch metrics
- ECS service events
- SNS email alerts

---

## 🔐 Seguridad

- Security Groups:
  - ALB → HTTP/HTTPS
  - ECS → only ALB
- IAM least privilege

---

## 👤 Autor

**Jonas Carrillo Carballo**  
Cloud Infrastructure & Security Engineer | AWS | SIEM | Virtualization 

