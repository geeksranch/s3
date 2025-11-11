# GCP Migration Strategy: Hybrid Cloud Setup

## Migration Overview

**Current State:**
- 100 Total Applications
- 70 Kubernetes-based applications
- 30 VM-based applications

**Target State:**
- Migrate 60 Kubernetes apps to GCP GKE
- Migrate 20 VM-based apps to GCP Compute Engine
- Retain 10 Kubernetes apps on-premise (hybrid)
- Retain 10 VM-based apps on-premise (hybrid)
- Enable bidirectional communication between GCP and on-premise

---

## Phase 1: Assessment & Planning (Weeks 1-4)

### Step 1.1: Application Discovery & Inventory

**Actions:**
1. Document all 100 applications with detailed metadata
2. Identify dependencies between applications
3. Categorize applications by migration complexity
4. Assess data residency and compliance requirements

**Template: Application Inventory Matrix**

```
Application_ID | Name | Type | Dependencies | Data_Size | Compliance | Complexity | Migration_Wave | Target_Platform
APP-K001 | User Service | K8s | APP-K002, APP-V005 | 50GB | GDPR | Medium | Wave-1 | GKE
APP-K002 | Auth Service | K8s | APP-V010 | 10GB | PCI-DSS | High | Wave-1 | GKE
APP-V001 | Legacy ERP | VM | APP-K001, APP-V002 | 500GB | SOX | High | Wave-3 | On-Prem (Hybrid)
```

### Step 1.2: Network Assessment

**Actions:**
1. Document current network architecture
2. Bandwidth requirements analysis
3. Latency sensitivity assessment
4. Security zones and firewall rules inventory

### Step 1.3: Migration Wave Planning

**Wave Strategy:**
- **Wave 1**: Low-risk, stateless applications (15 K8s + 5 VMs)
- **Wave 2**: Medium complexity applications (25 K8s + 10 VMs)
- **Wave 3**: Complex, stateful applications (20 K8s + 5 VMs)
- **Wave 4**: Hybrid setup validation and optimization

**Template: Migration Wave Plan**

```
Wave | Timeline | K8s Apps | VM Apps | Risk Level | Dependencies | Rollback Plan
Wave-1 | Weeks 5-8 | 15 | 5 | Low | Minimal | Direct cutback
Wave-2 | Weeks 9-14 | 25 | 10 | Medium | Moderate | Blue-Green
Wave-3 | Weeks 15-20 | 20 | 5 | High | Complex | Canary rollback
Wave-4 | Weeks 21-24 | 0 (Hybrid config) | 0 (Hybrid config) | Medium | All | Dual-run capable
```

---

## Phase 2: GCP Environment Setup (Weeks 3-6)

### Step 2.1: GCP Organization & Projects

**Actions:**
1. Create GCP Organization
2. Set up folder structure (Production, Staging, Development)
3. Create projects per environment
4. Configure billing accounts

**Template: GCP Project Structure**

```yaml
Organization: company-name
├── Folder: Production
│   ├── Project: prod-gke-cluster
│   ├── Project: prod-compute-vms
│   └── Project: prod-networking
├── Folder: Staging
│   ├── Project: staging-gke-cluster
│   └── Project: staging-compute-vms
└── Folder: Development
    ├── Project: dev-gke-cluster
    └── Project: dev-compute-vms
```

### Step 2.2: Networking Setup

**Actions:**
1. Create VPC networks
2. Configure subnets (per region/environment)
3. Set up Cloud VPN or Interconnect for hybrid connectivity
4. Configure Cloud DNS
5. Set up Cloud NAT for outbound traffic

**Template: Network Configuration**

```yaml
# VPC Configuration
vpc_networks:
  - name: prod-vpc
    subnets:
      - name: gke-subnet
        region: us-central1
        cidr: 10.0.0.0/20
      - name: vm-subnet
        region: us-central1
        cidr: 10.0.16.0/20
      - name: hybrid-subnet
        region: us-central1
        cidr: 10.0.32.0/20
    
# Hybrid Connectivity
interconnect:
  type: Cloud VPN  # or Dedicated Interconnect
  on_prem_gateway: 203.0.113.1
  gcp_gateway_region: us-central1
  tunnels:
    - name: tunnel-1
      on_prem_cidr: 192.168.0.0/16
      gcp_cidr: 10.0.0.0/16
      bgp_enabled: true
```

### Step 2.3: GKE Cluster Setup

**Actions:**
1. Create GKE clusters (Production, Staging, Dev)
2. Configure node pools
3. Enable necessary GKE features (Workload Identity, Binary Authorization)
4. Set up cluster autoscaling

**Template: GKE Cluster Configuration**

```yaml
# gke-cluster-config.yaml
apiVersion: container.cnf.cloud.google.com/v1
kind: GKECluster
metadata:
  name: prod-gke-cluster
spec:
  location: us-central1
  releaseChannel: REGULAR
  initialNodeCount: 3
  nodePools:
    - name: general-pool
      config:
        machineType: n2-standard-4
        diskSizeGb: 100
        diskType: pd-ssd
        preemptible: false
      autoscaling:
        minNodeCount: 3
        maxNodeCount: 20
    - name: compute-pool
      config:
        machineType: n2-standard-8
        diskSizeGb: 200
      autoscaling:
        minNodeCount: 2
        maxNodeCount: 15
  networkConfig:
    network: prod-vpc
    subnetwork: gke-subnet
    enablePrivateNodes: true
    enablePrivateEndpoint: false
  workloadIdentityConfig:
    enabled: true
  addonsConfig:
    httpLoadBalancing:
      disabled: false
    networkPolicyConfig:
      disabled: false
```

### Step 2.4: Security & IAM Setup

**Actions:**
1. Configure IAM roles and policies
2. Set up service accounts
3. Configure Workload Identity for GKE
4. Enable Cloud Armor for DDoS protection
5. Set up VPC Service Controls

**Template: IAM Configuration**

```yaml
# iam-roles.yaml
project_roles:
  - project: prod-gke-cluster
    members:
      - user:devops-team@company.com
    roles:
      - roles/container.admin
      - roles/compute.viewer
  
service_accounts:
  - name: gke-workload-sa
    project: prod-gke-cluster
    roles:
      - roles/cloudsql.client
      - roles/storage.objectViewer
  
  - name: vm-migration-sa
    project: prod-compute-vms
    roles:
      - roles/compute.instanceAdmin
      - roles/storage.admin
```

---

## Phase 3: Hybrid Connectivity Configuration (Weeks 5-7)

### Step 3.1: VPN/Interconnect Setup

**Actions:**
1. Provision Cloud VPN or Dedicated Interconnect
2. Configure on-premise VPN gateway
3. Establish IPSec tunnels
4. Configure BGP routing (if using)
5. Test connectivity and failover

**Template: VPN Configuration Script**

```bash
#!/bin/bash
# vpn-setup.sh

PROJECT_ID="prod-networking"
REGION="us-central1"
VPN_GATEWAY_NAME="on-prem-vpn-gateway"
ON_PREM_IP="203.0.113.1"
SHARED_SECRET="your-secure-shared-secret"

# Create VPN Gateway
gcloud compute vpn-gateways create ${VPN_GATEWAY_NAME} \
    --network=prod-vpc \
    --region=${REGION} \
    --project=${PROJECT_ID}

# Create External VPN Gateway
gcloud compute external-vpn-gateways create on-prem-gateway \
    --interfaces 0=${ON_PREM_IP} \
    --project=${PROJECT_ID}

# Create VPN Tunnel
gcloud compute vpn-tunnels create tunnel-to-on-prem \
    --peer-external-gateway=on-prem-gateway \
    --peer-external-gateway-interface=0 \
    --region=${REGION} \
    --ike-version=2 \
    --shared-secret=${SHARED_SECRET} \
    --router=hybrid-router \
    --vpn-gateway=${VPN_GATEWAY_NAME} \
    --interface=0 \
    --project=${PROJECT_ID}

# Create Cloud Router
gcloud compute routers create hybrid-router \
    --network=prod-vpc \
    --region=${REGION} \
    --asn=65001 \
    --project=${PROJECT_ID}

# Add BGP Peer
gcloud compute routers add-bgp-peer hybrid-router \
    --peer-name=on-prem-peer \
    --peer-asn=65000 \
    --interface=tunnel-to-on-prem \
    --peer-ip-address=169.254.1.1 \
    --region=${REGION} \
    --project=${PROJECT_ID}
```

### Step 3.2: DNS Configuration

**Actions:**
1. Set up Cloud DNS private zones
2. Configure DNS forwarding between GCP and on-premise
3. Set up split-horizon DNS for hybrid applications

**Template: DNS Configuration**

```yaml
# dns-config.yaml
dns_zones:
  - name: internal-zone
    dns_name: company.internal.
    visibility: private
    networks:
      - prod-vpc
    forwarders:
      - 192.168.1.10  # On-premise DNS
      - 192.168.1.11
  
  - name: gcp-zone
    dns_name: gcp.company.internal.
    visibility: private
    networks:
      - prod-vpc

dns_policies:
  - name: hybrid-dns-policy
    networks:
      - prod-vpc
    enable_inbound_forwarding: true
    enable_logging: true
```

### Step 3.3: Load Balancer Configuration

**Actions:**
1. Set up Global HTTP(S) Load Balancer
2. Configure backend services for GKE
3. Configure backend services for VMs
4. Set up health checks
5. Configure SSL certificates

**Template: Load Balancer Config**

```yaml
# load-balancer-config.yaml
global_load_balancer:
  name: hybrid-lb
  backends:
    - name: gke-backend
      type: GKE_SERVICE
      service_name: frontend-service
      namespace: production
      port: 80
      health_check:
        path: /health
        interval: 10s
    
    - name: vm-backend
      type: INSTANCE_GROUP
      instance_group: vm-ig-us-central1
      port: 8080
      health_check:
        path: /healthz
        interval: 10s
    
    - name: on-prem-backend
      type: NETWORK_ENDPOINT_GROUP
      network_endpoint_group: on-prem-neg
      port: 443
      health_check:
        path: /health
        interval: 15s
  
  routing_rules:
    - hosts: ["app1.company.com"]
      backend: gke-backend
    - hosts: ["app2.company.com"]
      backend: vm-backend
    - hosts: ["legacy.company.com"]
      backend: on-prem-backend
```

---

## Phase 4: Kubernetes Application Migration (Weeks 8-18)

### Step 4.1: Container Registry Setup

**Actions:**
1. Set up Artifact Registry
2. Configure image replication policies
3. Set up vulnerability scanning
4. Migrate existing container images

**Template: Registry Configuration**

```bash
#!/bin/bash
# setup-artifact-registry.sh

PROJECT_ID="prod-gke-cluster"
REGION="us-central1"
REPOSITORY_NAME="app-containers"

# Create Artifact Registry repository
gcloud artifacts repositories create ${REPOSITORY_NAME} \
    --repository-format=docker \
    --location=${REGION} \
    --description="Production container images" \
    --project=${PROJECT_ID}

# Configure Docker authentication
gcloud auth configure-docker ${REGION}-docker.pkg.dev

# Enable vulnerability scanning
gcloud artifacts repositories update ${REPOSITORY_NAME} \
    --location=${REGION} \
    --enable-vulnerability-scanning \
    --project=${PROJECT_ID}
```

### Step 4.2: Application Migration Process (Per App)

**Actions:**
1. Export Kubernetes manifests from on-premise
2. Modify manifests for GCP (service accounts, storage classes, etc.)
3. Push container images to Artifact Registry
4. Deploy to GKE staging environment
5. Test functionality
6. Deploy to production
7. Update DNS/routing
8. Monitor and validate

**Template: K8s Deployment Migration Checklist**

```markdown
## Migration Checklist: [APP-NAME]

### Pre-Migration
- [ ] Export current K8s manifests (deployments, services, configmaps, secrets)
- [ ] Document environment variables
- [ ] Identify persistent volumes and data
- [ ] List all dependencies
- [ ] Review resource requirements
- [ ] Backup application data

### Image Migration
- [ ] Pull images from on-premise registry
- [ ] Tag images for GCP Artifact Registry
- [ ] Push images to Artifact Registry
- [ ] Verify image vulnerability scan results

### Manifest Updates
- [ ] Update image references
- [ ] Configure Workload Identity
- [ ] Update StorageClass (if using persistent volumes)
- [ ] Configure ConfigMaps for GCP
- [ ] Update service type (LoadBalancer/NodePort)
- [ ] Add GCP-specific annotations

### Data Migration
- [ ] Create Cloud SQL/Cloud Storage resources
- [ ] Export data from on-premise databases
- [ ] Import data to GCP
- [ ] Verify data integrity

### Deployment
- [ ] Deploy to staging GKE cluster
- [ ] Run integration tests
- [ ] Performance testing
- [ ] Deploy to production GKE cluster
- [ ] Monitor metrics and logs

### Cutover
- [ ] Update DNS records
- [ ] Update load balancer routing
- [ ] Verify traffic flow
- [ ] Monitor error rates
- [ ] Decommission on-premise resources (after validation period)

### Post-Migration
- [ ] 24-hour monitoring
- [ ] Performance baseline comparison
- [ ] Cost analysis
- [ ] Document lessons learned
```

**Template: K8s Manifest Transformation**

```yaml
# Original On-Premise Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: production
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: user-service
        image: onprem-registry.company.local/user-service:v1.2.3
        env:
        - name: DATABASE_HOST
          value: "mysql.company.local"
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: user-data

---
# Migrated GCP Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: production
  labels:
    app: user-service
    version: v1.2.3
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
        version: v1.2.3
    spec:
      serviceAccountName: user-service-sa  # GCP Workload Identity
      containers:
      - name: user-service
        image: us-central1-docker.pkg.dev/prod-gke-cluster/app-containers/user-service:v1.2.3
        env:
        - name: DATABASE_HOST
          value: "10.1.2.3"  # Cloud SQL Private IP
        - name: GOOGLE_CLOUD_PROJECT
          value: "prod-gke-cluster"
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 1000m
            memory: 1Gi
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: user-data-gcp
---
# Updated PVC with GCP Storage Class
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: user-data-gcp
  namespace: production
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: standard-rwo  # GCP Standard Persistent Disk
  resources:
    requests:
      storage: 100Gi
---
# Service with GCP Load Balancer
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: production
  annotations:
    cloud.google.com/neg: '{"ingress": true}'
    cloud.google.com/backend-config: '{"default": "user-service-backend-config"}'
spec:
  type: LoadBalancer
  selector:
    app: user-service
  ports:
  - port: 80
    targetPort: 8080
    protocol: TCP
```

### Step 4.3: Stateful Application Migration

**Actions:**
1. Assess data migration strategy
2. Set up Cloud SQL or Cloud Storage
3. Perform data migration (offline or online)
4. Update application configurations
5. Validate data consistency

**Template: Data Migration Script**

```bash
#!/bin/bash
# database-migration.sh

SOURCE_DB_HOST="mysql.on-prem.local"
SOURCE_DB_NAME="userdb"
TARGET_CLOUDSQL_INSTANCE="prod-mysql-instance"
TARGET_DB_NAME="userdb"
BACKUP_BUCKET="gs://company-db-migration"

# Step 1: Create database backup
echo "Creating database backup..."
mysqldump -h ${SOURCE_DB_HOST} -u admin -p ${SOURCE_DB_NAME} | gzip > userdb_backup.sql.gz

# Step 2: Upload to Cloud Storage
echo "Uploading backup to Cloud Storage..."
gsutil cp userdb_backup.sql.gz ${BACKUP_BUCKET}/

# Step 3: Import to Cloud SQL
echo "Importing to Cloud SQL..."
gcloud sql import sql ${TARGET_CLOUDSQL_INSTANCE} \
    ${BACKUP_BUCKET}/userdb_backup.sql.gz \
    --database=${TARGET_DB_NAME}

# Step 4: Verify record counts
echo "Verifying migration..."
SOURCE_COUNT=$(mysql -h ${SOURCE_DB_HOST} -u admin -p -D ${SOURCE_DB_NAME} -e "SELECT COUNT(*) FROM users;" -s -N)
TARGET_COUNT=$(gcloud sql connect ${TARGET_CLOUDSQL_INSTANCE} --user=root --database=${TARGET_DB_NAME} -e "SELECT COUNT(*) FROM users;" -s -N)

echo "Source records: ${SOURCE_COUNT}"
echo "Target records: ${TARGET_COUNT}"

if [ "$SOURCE_COUNT" == "$TARGET_COUNT" ]; then
    echo "Migration successful!"
else
    echo "Migration verification failed!"
    exit 1
fi
```

---

## Phase 5: VM-Based Application Migration (Weeks 10-16)

### Step 5.1: VM Discovery and Assessment

**Actions:**
1. Inventory all VMs (OS, specs, applications)
2. Identify migration approach (lift-and-shift vs. re-platform)
3. Assess licensing requirements
4. Plan cutover strategy

**Template: VM Migration Assessment**

```
VM_ID | Hostname | OS | vCPUs | RAM | Disk | Apps | Migration_Method | GCP_Machine_Type | Special_Requirements
VM-001 | app-server-01 | Ubuntu 20.04 | 4 | 16GB | 200GB | Java API | Migrate for Compute | n2-standard-4 | None
VM-002 | db-server-01 | RHEL 8 | 8 | 32GB | 500GB | PostgreSQL | Manual migration | n2-highmem-8 | Cloud SQL alternative
VM-003 | legacy-app-01 | Windows Server 2019 | 4 | 8GB | 100GB | .NET App | Migrate for Compute | n2-standard-4 | Windows license
```

### Step 5.2: VM Migration Tools Setup

**Actions:**
1. Install Migrate for Compute Engine (formerly Velostrata)
2. Configure migration manager
3. Set up migration waves
4. Configure network settings

**Template: Migrate for Compute Engine Setup**

```bash
#!/bin/bash
# setup-migrate-for-compute.sh

PROJECT_ID="prod-compute-vms"
REGION="us-central1"
ZONE="us-central1-a"

# Enable required APIs
gcloud services enable compute.googleapis.com \
    vmmigration.googleapis.com \
    --project=${PROJECT_ID}

# Create service account for migration
gcloud iam service-accounts create vm-migration-sa \
    --display-name="VM Migration Service Account" \
    --project=${PROJECT_ID}

# Grant necessary permissions
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
    --member="serviceAccount:vm-migration-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/compute.admin"

gcloud projects add-iam-policy-binding ${PROJECT_ID} \
    --member="serviceAccount:vm-migration-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/vmmigration.admin"

# Create migration manager
gcloud vmmigration sources create on-prem-source \
    --location=${REGION} \
    --source-type=vmware \
    --project=${PROJECT_ID}
```

### Step 5.3: VM Migration Process

**Actions:**
1. Install migration agent on source VMs
2. Configure replication
3. Test clone in GCP
4. Perform final sync
5. Cutover to GCP
6. Validate functionality

**Template: VM Migration Runbook**

```markdown
## VM Migration Runbook: [VM-HOSTNAME]

### Pre-Migration (T-7 days)
1. **VM Assessment**
   - Document current configuration
   - List installed applications
   - Identify dependencies
   - Review backup status

2. **GCP Preparation**
   - Create target instance template
   - Configure VPC and firewall rules
   - Prepare persistent disks
   - Set up monitoring alerts

3. **Replication Setup**
   - Install migration agent on source VM
   - Configure replication settings
   - Start initial replication
   - Monitor replication status

### Migration Day (T-0)
1. **Pre-Cutover (2 hours before)**
   - Final replication sync
   - Notify stakeholders
   - Create test clone in GCP
   - Validate test clone functionality

2. **Cutover Window**
   - Stop applications on source VM
   - Perform final sync
   - Detach from source
   - Start GCP instance
   - Update DNS records
   - Update load balancer backend

3. **Validation (immediately after)**
   - Verify application functionality
   - Check connectivity to dependencies
   - Review logs for errors
   - Performance baseline check

### Post-Migration (T+24 hours)
1. **Monitoring**
   - CPU/Memory utilization
   - Network traffic patterns
   - Application error rates
   - User feedback

2. **Optimization**
   - Right-size instance if needed
   - Adjust disk performance
   - Fine-tune monitoring alerts

3. **Cleanup (T+7 days)**
   - Decommission source VM
   - Remove replication configuration
   - Update documentation
```

**Template: Terraform VM Configuration**

```hcl
# vm-instance.tf

resource "google_compute_instance" "app_server" {
  name         = "app-server-01"
  machine_type = "n2-standard-4"
  zone         = "us-central1-a"
  project      = "prod-compute-vms"

  tags = ["http-server", "https-server", "app-tier"]

  boot_disk {
    initialize_params {
      image = "ubuntu-os-cloud/ubuntu-2004-lts"
      size  = 200
      type  = "pd-ssd"
    }
  }

  network_interface {
    network    = "prod-vpc"
    subnetwork = "vm-subnet"
    
    # Private IP
    network_ip = "10.0.16.10"
  }

  metadata = {
    enable-oslogin = "TRUE"
    startup-script = file("${path.module}/startup-script.sh")
  }

  service_account {
    email  = "vm-migration-sa@prod-compute-vms.iam.gserviceaccount.com"
    scopes = ["cloud-platform"]
  }

  labels = {
    environment = "production"
    application = "user-api"
    migrated    = "true"
  }

  scheduling {
    automatic_restart   = true
    on_host_maintenance = "MIGRATE"
  }
}

# Firewall rules
resource "google_compute_firewall" "app_server_fw" {
  name    = "allow-app-server-traffic"
  network = "prod-vpc"
  project = "prod-compute-vms"

  allow {
    protocol = "tcp"
    ports    = ["80", "443", "8080"]
  }

  source_ranges = ["10.0.0.0/16", "192.168.0.0/16"]  # GCP and On-Prem
  target_tags   = ["app-tier"]
}

# Health check
resource "google_compute_health_check" "app_server_health" {
  name               = "app-server-health-check"
  check_interval_sec = 10
  timeout_sec        = 5
  project            = "prod-compute-vms"

  http_health_check {
    port         = 8080
    request_path = "/health"
  }
}

# Instance group
resource "google_compute_instance_group" "app_servers" {
  name    = "app-server-ig"
  zone    = "us-central1-a"
  project = "prod-compute-vms"

  instances = [
    google_compute_instance.app_server.id
  ]

  named_port {
    name = "http"
    port = 8080
  }
}
```

---

## Phase 6: Hybrid Configuration (Weeks 17-22)

### Step 6.1: Configure Remaining On-Premise Apps

**Actions:**
1. Update network routing for hybrid connectivity
2. Configure service discovery across environments
3. Set up cross-environment monitoring
4. Implement security policies for hybrid traffic

**Template: Hybrid Application Configuration**

```yaml
# hybrid-service-config.yaml

# On-Premise K8s Service (exported to GCP)
apiVersion: v1
kind: Service
metadata:
  name: on-prem-legacy-api
  namespace: production
  annotations:
    cloud.google.com/neg: '{"exposed_ports": {"8080":{"name": "legacy-api-neg"}}}'
spec:
  type: ClusterIP
  selector:
    app: legacy-api
  ports:
  - port: 8080
    targetPort: 8080

---
# GCP Network Endpoint Group (pointing to on-premise)
apiVersion: compute.cnrm.cloud.google.com/v1beta1
kind: ComputeNetworkEndpointGroup
metadata:
  name: on-prem-backend-neg
  namespace: production
spec:
  location: us-central1-a
  networkEndpointType: NON_GCP_PRIVATE_IP_PORT
  network:
    name: prod-vpc
  subnetwork:
    name: hybrid-subnet

---
# Backend Service combining GCP and On-Premise
apiVersion: compute.cnrm.cloud.google.com/v1beta1
kind: ComputeBackendService
metadata:
  name: hybrid-api-backend
  namespace: production
spec:
  loadBalancingScheme: EXTERNAL
  protocol: HTTP
  backends:
  - group:
      name: gke-api-neg  # GCP service
    balancingMode: RATE
    maxRatePerEndpoint: 100
  - group:
      name: on-prem-backend-neg  # On-premise service
    balancingMode: RATE
    maxRatePerEndpoint: 50
  healthChecks:
  - name: hybrid-health-check
  sessionAffinity: CLIENT_IP
  affinityCookieTtlSec: 3600
```

### Step 6.2: Service Mesh Configuration (Optional)

**Actions:**
1. Deploy Anthos Service Mesh or Istio
2. Configure multi-cluster service discovery
3. Set up traffic management policies
4. Implement mTLS across environments

**Template: Istio Multi-Cluster Configuration**

```yaml
# istio-multicluster-config.yaml

# GCP Cluster Gateway
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: cross-cluster-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: tls
      protocol: TLS
    tls:
      mode: AUTO_PASSTHROUGH
    hosts:
    - "*.on-prem.local"

---
# Service Entry for On-Premise Services
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: on-prem-services
  namespace: production
spec:
  hosts:
  - "legacy-api.on-prem.local"
  location: MESH_EXTERNAL
  ports:
  - number: 8080
    name: http
    protocol: HTTP
  resolution: DNS
  endpoints:
  - address: 192.168.10.50  # On-premise service IP

---
# Virtual Service for Traffic Routing
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: hybrid-routing
  namespace: production
spec:
  hosts:
  - api.company.com
  http:
  - match:
    - uri:
        prefix: /v1/legacy
    route:
    - destination:
        host: legacy-api.on-prem.local
        port:
          number: 8080
      weight: 100
  - match:
    - uri:
        prefix: /v2
    route:
    - destination:
        host: new-api.production.svc.cluster.local
        port:
          number: 8080
      weight: 100

---
# Destination Rule with Circuit Breaking
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: on-prem-circuit-breaker
  namespace: production
spec:
  host: legacy-api.on-prem.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        maxRequestsPerConnection: 2
    outlierDetection:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
```

### Step 6.3: Data Synchronization Strategy

**Actions:**
1. Configure database replication between GCP and on-premise
2. Set up file sync for shared storage
3. Implement data consistency checks
4. Configure backup and disaster recovery

**Template: Database Replication Configuration**

```yaml
# Cloud SQL Replication from On-Premise
cloud_sql_replica:
  source_database:
    type: external_mysql
    host: 192.168.10.20
    port: 3306
    username: replication_user
  
  target_cloudsql:
    instance_name: prod-mysql-replica
    tier: db-n1-highmem-4
    region: us-central1
    
  replication_config:
    replication_method: async
    ssl_required: true
    verify_server_certificate: true
    
  monitoring:
    lag_threshold_seconds: 60
    alert_email: dba-team@company.com
```

**Template: File Synchronization Script**

```bash
#!/bin/bash
# file-sync-bidirectional.sh

GCS_BUCKET="gs://company-shared-data"
ON_PREM_NFS="/mnt/shared-data"
SYNC_LOG="/var/log/gcs-sync.log"

# Function to sync from on-premise to GCS
sync_to_gcs() {
    echo "[$(date)] Starting sync to GCS..." >> ${SYNC_LOG}
    gsutil -m rsync -r -d ${ON_PREM_NFS} ${GCS_BUCKET} >> ${SYNC_LOG} 2>&1
    
    if [ $? -eq 0 ]; then
        echo "[$(date)] Sync to GCS completed successfully" >> ${SYNC_LOG}
    else
        echo "[$(date)] ERROR: Sync to GCS failed" >> ${SYNC_LOG}
        # Send alert
        curl -X POST https://hooks.slack.com/services/YOUR/WEBHOOK/URL \
            -H 'Content-Type: application/json' \
            -d '{"text":"GCS sync failed - check logs"}'
    fi
}

# Function to sync from GCS to on-premise
sync_from_gcs() {
    echo "[$(date)] Starting sync from GCS..." >> ${SYNC_LOG}
    gsutil -m rsync -r -d ${GCS_BUCKET} ${ON_PREM_NFS} >> ${SYNC_LOG} 2>&1
    
    if [ $? -eq 0 ]; then
        echo "[$(date)] Sync from GCS completed successfully" >> ${SYNC_LOG}
    else
        echo "[$(date)] ERROR: Sync from GCS failed" >> ${SYNC_LOG}
    fi
}

# Determine sync direction based on modification times
if [ -f "${ON_PREM_NFS}/.last_modified" ] && [ -f "/tmp/gcs_last_modified" ]; then
    ON_PREM_TIME=$(cat ${ON_PREM_NFS}/.last_modified)
    GCS_TIME=$(cat /tmp/gcs_last_modified)
    
    if [ ${ON_PREM_TIME} -gt ${GCS_TIME} ]; then
        sync_to_gcs
    else
        sync_from_gcs
    fi
else
    # Default: bidirectional sync
    sync_to_gcs
    sync_from_gcs
fi

# Update timestamps
date +%s > ${ON_PREM_NFS}/.last_modified
gsutil cp ${ON_PREM_NFS}/.last_modified ${GCS_BUCKET}/.last_modified
date +%s > /tmp/gcs_last_modified
```

---

## Phase 7: Monitoring & Observability (Weeks 18-22)

### Step 7.1: Centralized Logging

**Actions:**
1. Configure Cloud Logging for GCP resources
2. Set up log aggregation from on-premise
3. Create log-based metrics
4. Configure log retention policies

**Template: Logging Configuration**

```yaml
# logging-config.yaml

log_sinks:
  # GKE logs to BigQuery
  - name: gke-logs-to-bigquery
    destination: bigquery.googleapis.com/projects/prod-gke-cluster/datasets/kubernetes_logs
    filter: |
      resource.type="k8s_container"
      severity>=WARNING
    
  # VM logs to Cloud Storage for long-term retention
  - name: vm-logs-to-storage
    destination: storage.googleapis.com/company-logs-archive
    filter: |
      resource.type="gce_instance"
    
  # Security logs to Security Command Center
  - name: security-logs
    destination: securitycenter.googleapis.com
    filter: |
      protoPayload.methodName=~"*.setIamPolicy"
      OR protoPayload.methodName=~"storage.*.delete"

log_based_metrics:
  - name: application_errors
    filter: |
      resource.type="k8s_container"
      jsonPayload.level="ERROR"
    metric_kind: DELTA
    value_type: INT64
    
  - name: api_latency_high
    filter: |
      resource.type="k8s_container"
      jsonPayload.latency_ms>1000
    metric_kind: DELTA
    value_type: INT64

# On-Premise log forwarding via Fluentd
fluentd_config: |
  <source>
    @type tail
    path /var/log/applications/*.log
    pos_file /var/log/fluentd/app.log.pos
    tag on-prem.application
    <parse>
      @type json
    </parse>
  </source>
  
  <match on-prem.**>
    @type google_cloud
    project_id prod-gke-cluster
    use_metadata_service false
    private_key_path /etc/fluentd/gcp-key.json
    buffer_type file
    buffer_path /var/log/fluentd/buffer
    flush_interval 5s
  </match>
```

### Step 7.2: Monitoring and Alerting

**Actions:**
1. Configure Cloud Monitoring dashboards
2. Set up alerting policies
3. Create uptime checks
4. Configure PagerDuty/Slack integration

**Template: Monitoring Dashboard**

```json
{
  "displayName": "Hybrid Infrastructure Dashboard",
  "mosaicLayout": {
    "columns": 12,
    "tiles": [
      {
        "width": 6,
        "height": 4,
        "widget": {
          "title": "GKE Pod Status",
          "xyChart": {
            "dataSets": [
              {
                "timeSeriesQuery": {
                  "timeSeriesFilter": {
                    "filter": "resource.type=\"k8s_pod\" metric.type=\"kubernetes.io/pod/phase\"",
                    "aggregation": {
                      "alignmentPeriod": "60s",
                      "perSeriesAligner": "ALIGN_MEAN",
                      "crossSeriesReducer": "REDUCE_SUM",
                      "groupByFields": ["resource.pod_name"]
                    }
                  }
                }
              }
            ]
          }
        }
      },
      {
        "xPos": 6,
        "width": 6,
        "height": 4,
        "widget": {
          "title": "VM CPU Utilization",
          "xyChart": {
            "dataSets": [
              {
                "timeSeriesQuery": {
                  "timeSeriesFilter": {
                    "filter": "resource.type=\"gce_instance\" metric.type=\"compute.googleapis.com/instance/cpu/utilization\"",
                    "aggregation": {
                      "alignmentPeriod": "60s",
                      "perSeriesAligner": "ALIGN_MEAN"
                    }
                  }
                }
              }
            ]
          }
        }
      },
      {
        "yPos": 4,
        "width": 12,
        "height": 4,
        "widget": {
          "title": "Hybrid Connectivity Health",
          "xyChart": {
            "dataSets": [
              {
                "timeSeriesQuery": {
                  "timeSeriesFilter": {
                    "filter": "resource.type=\"vpn_gateway\" metric.type=\"compute.googleapis.com/vpn/tunnel_established\"",
                    "aggregation": {
                      "alignmentPeriod": "60s",
                      "perSeriesAligner": "ALIGN_MEAN"
                    }
                  }
                }
              }
            ]
          }
        }
      },
      {
        "yPos": 8,
        "width": 6,
        "height": 4,
        "widget": {
          "title": "Application Error Rate",
          "xyChart": {
            "dataSets": [
              {
                "timeSeriesQuery": {
                  "timeSeriesFilter": {
                    "filter": "metric.type=\"logging.googleapis.com/user/application_errors\"",
                    "aggregation": {
                      "alignmentPeriod": "60s",
                      "perSeriesAligner": "ALIGN_RATE",
                      "crossSeriesReducer": "REDUCE_SUM"
                    }
                  }
                }
              }
            ]
          }
        }
      },
      {
        "xPos": 6,
        "yPos": 8,
        "width": 6,
        "height": 4,
        "widget": {
          "title": "Database Replication Lag",
          "xyChart": {
            "dataSets": [
              {
                "timeSeriesQuery": {
                  "timeSeriesFilter": {
                    "filter": "resource.type=\"cloudsql_database\" metric.type=\"cloudsql.googleapis.com/database/replication/replica_lag\"",
                    "aggregation": {
                      "alignmentPeriod": "60s",
                      "perSeriesAligner": "ALIGN_MAX"
                    }
                  }
                }
              }
            ]
          }
        }
      }
    ]
  }
}
```

**Template: Alerting Policies**

```yaml
# alerting-policies.yaml

alert_policies:
  - display_name: "High CPU Usage - VMs"
    conditions:
      - display_name: "CPU > 80% for 5 minutes"
        condition_threshold:
          filter: |
            resource.type="gce_instance"
            metric.type="compute.googleapis.com/instance/cpu/utilization"
          comparison: COMPARISON_GT
          threshold_value: 0.8
          duration: 300s
          aggregations:
            - alignment_period: 60s
              per_series_aligner: ALIGN_MEAN
    notification_channels:
      - "projects/prod-compute-vms/notificationChannels/12345"
    alert_strategy:
      auto_close: 1800s
    
  - display_name: "GKE Pod Restart Loop"
    conditions:
      - display_name: "Pod restarted > 5 times in 10 minutes"
        condition_threshold:
          filter: |
            resource.type="k8s_pod"
            metric.type="kubernetes.io/pod/restart_count"
          comparison: COMPARISON_GT
          threshold_value: 5
          duration: 600s
          aggregations:
            - alignment_period: 60s
              per_series_aligner: ALIGN_DELTA
              cross_series_reducer: REDUCE_SUM
              group_by_fields:
                - resource.pod_name
                - resource.namespace_name
    notification_channels:
      - "projects/prod-gke-cluster/notificationChannels/12345"
    
  - display_name: "VPN Tunnel Down"
    conditions:
      - display_name: "VPN tunnel disconnected"
        condition_threshold:
          filter: |
            resource.type="vpn_gateway"
            metric.type="compute.googleapis.com/vpn/tunnel_established"
          comparison: COMPARISON_LT
          threshold_value: 1
          duration: 60s
    notification_channels:
      - "projects/prod-networking/notificationChannels/67890"
    alert_strategy:
      auto_close: 300s
    severity: CRITICAL
    
  - display_name: "Database Replication Lag High"
    conditions:
      - display_name: "Replication lag > 60 seconds"
        condition_threshold:
          filter: |
            resource.type="cloudsql_database"
            metric.type="cloudsql.googleapis.com/database/replication/replica_lag"
          comparison: COMPARISON_GT
          threshold_value: 60
          duration: 120s
    notification_channels:
      - "projects/prod-gke-cluster/notificationChannels/12345"
    
  - display_name: "Application Error Rate Spike"
    conditions:
      - display_name: "Error rate > 10 per minute"
        condition_threshold:
          filter: |
            metric.type="logging.googleapis.com/user/application_errors"
          comparison: COMPARISON_GT
          threshold_value: 10
          duration: 60s
          aggregations:
            - alignment_period: 60s
              per_series_aligner: ALIGN_RATE
    notification_channels:
      - "projects/prod-gke-cluster/notificationChannels/12345"
```

**Template: Notification Channel Configuration**

```bash
#!/bin/bash
# setup-notification-channels.sh

PROJECT_ID="prod-gke-cluster"

# Email notification channel
gcloud alpha monitoring channels create \
    --display-name="DevOps Team Email" \
    --type=email \
    --channel-labels=email_address=devops@company.com \
    --project=${PROJECT_ID}

# Slack notification channel
gcloud alpha monitoring channels create \
    --display-name="Slack #alerts" \
    --type=slack \
    --channel-labels=url=https://hooks.slack.com/services/YOUR/WEBHOOK/URL \
    --project=${PROJECT_ID}

# PagerDuty notification channel
gcloud alpha monitoring channels create \
    --display-name="PagerDuty On-Call" \
    --type=pagerduty \
    --channel-labels=service_key=YOUR_PAGERDUTY_SERVICE_KEY \
    --project=${PROJECT_ID}

# SMS notification channel
gcloud alpha monitoring channels create \
    --display-name="Critical SMS Alert" \
    --type=sms \
    --channel-labels=number=+1234567890 \
    --project=${PROJECT_ID}
```

### Step 7.3: Performance Monitoring

**Actions:**
1. Set up Application Performance Monitoring (APM)
2. Configure distributed tracing
3. Monitor SLIs/SLOs
4. Create performance dashboards

**Template: SLO Configuration**

```yaml
# slo-config.yaml

service_level_objectives:
  - service: user-api
    slo_id: availability-slo
    display_name: "User API Availability"
    goal: 0.999  # 99.9% availability
    rolling_period_days: 30
    
    service_level_indicator:
      request_based:
        good_total_ratio:
          good_service_filter: |
            resource.type="k8s_pod"
            resource.labels.namespace_name="production"
            resource.labels.pod_name=~"user-api-.*"
            metric.type="logging.googleapis.com/user/request_count"
            metric.labels.status_code<500
          
          total_service_filter: |
            resource.type="k8s_pod"
            resource.labels.namespace_name="production"
            resource.labels.pod_name=~"user-api-.*"
            metric.type="logging.googleapis.com/user/request_count"
  
  - service: user-api
    slo_id: latency-slo
    display_name: "User API Latency"
    goal: 0.95  # 95% of requests < 500ms
    rolling_period_days: 30
    
    service_level_indicator:
      request_based:
        distribution_cut:
          distribution_filter: |
            resource.type="k8s_pod"
            resource.labels.namespace_name="production"
            metric.type="logging.googleapis.com/user/api_latency_high"
          
          range:
            min: 0
            max: 500  # milliseconds

  - service: database
    slo_id: db-performance-slo
    display_name: "Database Query Performance"
    goal: 0.99  # 99% of queries < 100ms
    rolling_period_days: 7
    
    service_level_indicator:
      request_based:
        distribution_cut:
          distribution_filter: |
            resource.type="cloudsql_database"
            metric.type="cloudsql.googleapis.com/database/mysql/queries"
          
          range:
            min: 0
            max: 100
```

---

## Phase 8: Security & Compliance (Weeks 19-23)

### Step 8.1: Security Hardening

**Actions:**
1. Configure Binary Authorization for GKE
2. Enable Security Command Center
3. Set up vulnerability scanning
4. Implement least privilege access
5. Configure encryption at rest and in transit

**Template: Security Configuration**

```yaml
# security-config.yaml

# Binary Authorization Policy
binary_authorization:
  admission_whitelist_patterns:
    - namePattern: "kube-system/*"
    - namePattern: "istio-system/*"
  
  default_admission_rule:
    evaluation_mode: REQUIRE_ATTESTATION
    enforcement_mode: ENFORCED_BLOCK_AND_AUDIT_LOG
    require_attestations_by:
      - projects/prod-gke-cluster/attestors/prod-attestor
  
  cluster_admission_rules:
    us-central1-a.prod-gke-cluster:
      evaluation_mode: REQUIRE_ATTESTATION
      enforcement_mode: ENFORCED_BLOCK_AND_AUDIT_LOG

# VPC Service Controls
vpc_service_controls:
  perimeter_name: secure-perimeter
  restricted_services:
    - storage.googleapis.com
    - bigquery.googleapis.com
    - compute.googleapis.com
  
  ingress_policies:
    - ingress_from:
        identities:
          - serviceAccount:vm-migration-sa@prod-compute-vms.iam.gserviceaccount.com
        sources:
          - resource: projects/12345  # On-premise project
      ingress_to:
        operations:
          - service_name: storage.googleapis.com
            method_selectors:
              - method: "*"
  
  egress_policies:
    - egress_from:
        identities:
          - serviceAccount:gke-workload-sa@prod-gke-cluster.iam.gserviceaccount.com
      egress_to:
        resources:
          - projects/12345
        operations:
          - service_name: compute.googleapis.com

# Network Security
network_security:
  cloud_armor_policies:
    - name: ddos-protection
      rules:
        - priority: 1000
          description: "Rate limiting"
          action: rate_based_ban
          rate_limit_options:
            conform_action: allow
            exceed_action: deny(429)
            enforce_on_key: IP
            rate_limit_threshold:
              count: 100
              interval_sec: 60
        
        - priority: 2000
          description: "Block known bad IPs"
          action: deny(403)
          match:
            src_ip_ranges:
              - "203.0.113.0/24"  # Example bad IP range
        
        - priority: 3000
          description: "Geo-blocking"
          action: deny(403)
          match:
            expr:
              expression: "origin.region_code in ['XX', 'YY']"
        
        - priority: 2147483647
          description: "Default allow"
          action: allow
          match:
            versioned_expr: SRC_IPS_V1
            config:
              src_ip_ranges:
                - "*"

# Encryption
encryption:
  kms_config:
    key_ring: prod-keyring
    location: us-central1
    keys:
      - name: gke-etcd-encryption
        purpose: ENCRYPT_DECRYPT
        rotation_period: 90d
      
      - name: cloudsql-encryption
        purpose: ENCRYPT_DECRYPT
        rotation_period: 90d
      
      - name: gcs-bucket-encryption
        purpose: ENCRYPT_DECRYPT
        rotation_period: 90d
  
  application_layer_encryption:
    - service: cloud-sql
      cmek: projects/prod-gke-cluster/locations/us-central1/keyRings/prod-keyring/cryptoKeys/cloudsql-encryption
    
    - service: gcs
      cmek: projects/prod-gke-cluster/locations/us-central1/keyRings/prod-keyring/cryptoKeys/gcs-bucket-encryption
    
    - service: gke-etcd
      cmek: projects/prod-gke-cluster/locations/us-central1/keyRings/prod-keyring/cryptoKeys/gke-etcd-encryption
```

**Template: Security Scanning Script**

```bash
#!/bin/bash
# security-scanning.sh

PROJECT_ID="prod-gke-cluster"
REPO_NAME="app-containers"
REGION="us-central1"

# Enable Container Analysis API
gcloud services enable containeranalysis.googleapis.com \
    --project=${PROJECT_ID}

# Scan all images in Artifact Registry
echo "Scanning container images for vulnerabilities..."
gcloud artifacts docker images list ${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO_NAME} \
    --format="value(IMAGE)" | while read IMAGE; do
    
    echo "Scanning ${IMAGE}..."
    
    # Get vulnerabilities
    gcloud artifacts docker images describe ${IMAGE} \
        --show-package-vulnerability \
        --format=json > /tmp/scan_${IMAGE##*/}.json
    
    # Check for CRITICAL vulnerabilities
    CRITICAL_COUNT=$(jq '[.package_vulnerability_summary.counts[] | select(.severity=="CRITICAL")] | length' /tmp/scan_${IMAGE##*/}.json)
    
    if [ "$CRITICAL_COUNT" -gt 0 ]; then
        echo "WARNING: Found ${CRITICAL_COUNT} CRITICAL vulnerabilities in ${IMAGE}"
        # Send alert
        curl -X POST https://hooks.slack.com/services/YOUR/WEBHOOK/URL \
            -H 'Content-Type: application/json' \
            -d "{\"text\":\"CRITICAL vulnerabilities found in ${IMAGE}\"}"
    fi
done

# Scan GCE instances with OS Config
echo "Scanning VM instances for vulnerabilities..."
gcloud compute instances os-inventory list-vulnerabilities \
    --project=${PROJECT_ID} \
    --format=json > /tmp/vm_vulnerabilities.json

# Generate security report
echo "Generating security report..."
cat << EOF > /tmp/security_report.md
# Security Scan Report - $(date +%Y-%m-%d)

## Container Vulnerabilities
$(find /tmp -name "scan_*.json" -exec jq -r '.package_vulnerability_summary' {} \;)

## VM Vulnerabilities
$(jq -r '.[]' /tmp/vm_vulnerabilities.json)

## Recommendations
- Update base images to latest versions
- Patch all CRITICAL and HIGH vulnerabilities within 7 days
- Review and update security policies
EOF

# Upload report to Cloud Storage
gsutil cp /tmp/security_report.md gs://company-security-reports/$(date +%Y-%m-%d)-report.md
```

### Step 8.2: Compliance Configuration

**Actions:**
1. Configure audit logging
2. Set up compliance monitoring
3. Implement data governance policies
4. Configure access controls for compliance

**Template: Compliance Configuration**

```yaml
# compliance-config.yaml

# Audit Logging
audit_config:
  audit_log_configs:
    - log_type: ADMIN_READ
      exempted_members:
        - serviceAccount:monitoring@prod-gke-cluster.iam.gserviceaccount.com
    
    - log_type: DATA_READ
      exempted_members: []
    
    - log_type: DATA_WRITE
      exempted_members: []

# Data Classification
data_classification:
  dlp_inspect_templates:
    - display_name: "PII Detection"
      inspect_config:
        info_types:
          - name: PERSON_NAME
          - name: EMAIL_ADDRESS
          - name: PHONE_NUMBER
          - name: CREDIT_CARD_NUMBER
          - name: US_SOCIAL_SECURITY_NUMBER
        min_likelihood: LIKELY
    
    - display_name: "Financial Data"
      inspect_config:
        info_types:
          - name: CREDIT_CARD_NUMBER
          - name: IBAN_CODE
          - name: SWIFT_CODE
        min_likelihood: POSSIBLE

  dlp_deidentify_templates:
    - display_name: "Mask PII"
      deidentify_config:
        info_type_transformations:
          transformations:
            - primitive_transformation:
                character_mask_config:
                  masking_character: "*"
                  number_to_mask: 0
              info_types:
                - name: CREDIT_CARD_NUMBER

# Retention Policies
retention_policies:
  - resource_type: "cloudsql_database"
    retention_days: 90
    policy: "GDPR compliant - 90 day retention"
  
  - resource_type: "gcs_bucket"
    bucket_name: "user-data-bucket"
    retention_days: 365
    policy: "Financial records - 1 year retention"
  
  - resource_type: "cloud_logging"
    log_type: "audit_logs"
    retention_days: 400
    policy: "SOX compliance - 400 day retention"

# Access Controls
access_controls:
  - role: "roles/viewer"
    members:
      - group:auditors@company.com
    condition:
      title: "Read-only access during business hours"
      expression: |
        request.time.getHours("America/New_York") >= 9 &&
        request.time.getHours("America/New_York") <= 17
  
  - role: "roles/editor"
    members:
      - group:developers@company.com
    condition:
      title: "Edit access for non-production only"
      expression: |
        resource.name.startsWith("projects/dev-") ||
        resource.name.startsWith("projects/staging-")
```

---

## Phase 9: Cost Optimization (Weeks 20-24)

### Step 9.1: Cost Monitoring Setup

**Actions:**
1. Enable billing export to BigQuery
2. Create cost dashboards
3. Set up budget alerts
4. Configure resource quotas

**Template: Cost Management Configuration**

```yaml
# cost-management-config.yaml

# Budget Alerts
budgets:
  - display_name: "Production GKE Monthly Budget"
    budget_filter:
      projects:
        - projects/prod-gke-cluster
      services:
        - services/6F81-5844-456A  # GKE service ID
    amount:
      specified_amount:
        currency_code: USD
        units: 10000  # $10,000/month
    threshold_rules:
      - threshold_percent: 0.5
        spend_basis: CURRENT_SPEND
      - threshold_percent: 0.9
        spend_basis: CURRENT_SPEND
      - threshold_percent: 1.0
        spend_basis: CURRENT_SPEND
    notifications:
      pub_sub_topic: projects/prod-gke-cluster/topics/budget-alerts
      monitoring_notification_channels:
        - projects/prod-gke-cluster/notificationChannels/12345

  - display_name: "Compute Engine Monthly Budget"
    budget_filter:
      projects:
        - projects/prod-compute-vms
      services:
        - services/6F81-5844-456B  # Compute Engine service ID
    amount:
      specified_amount:
        currency_code: USD
        units: 5000  # $5,000/month
    threshold_rules:
      - threshold_percent: 0.8
      - threshold_percent: 1.0

# Resource Quotas
quotas:
  - project: prod-gke-cluster
    region: us-central1
    quotas:
      - metric: compute.googleapis.com/cpus
        limit: 100
      - metric: compute.googleapis.com/ssd_total_storage
        limit: 10240  # 10 TB
  
  - project: prod-compute-vms
    region: us-central1
    quotas:
      - metric: compute.googleapis.com/instances
        limit: 50
      - metric: compute.googleapis.com/cpus
        limit: 200

# Committed Use Discounts
committed_use_discounts:
  - project: prod-gke-cluster
    region: us-central1
    resource_type: VCPU
    amount: 50
    plan: TWELVE_MONTH
  
  - project: prod-gke-cluster
    region: us-central1
    resource_type: MEMORY
    amount: 200  # GB
    plan: TWELVE_MONTH
```

**Template: Cost Analysis Query (BigQuery)**

```sql
-- cost-analysis.sql

-- Monthly cost by service
SELECT
  DATE_TRUNC(usage_start_time, MONTH) as month,
  service.description as service_name,
  SUM(cost) as total_cost,
  SUM(usage.amount) as total_usage,
  usage.unit as usage_unit
FROM
  `project.billing_export.gcp_billing_export_v1_XXXXXX`
WHERE
  DATE(usage_start_time) >= DATE_SUB(CURRENT_DATE(), INTERVAL 6 MONTH)
GROUP BY
  month, service_name, usage_unit
ORDER BY
  month DESC, total_cost DESC;

-- Cost by project and environment
SELECT
  project.name as project_name,
  labels.value as environment,
  service.description as service_name,
  SUM(cost) as total_cost
FROM
  `project.billing_export.gcp_billing_export_v1_XXXXXX`,
  UNNEST(labels) as labels
WHERE
  DATE(usage_start_time) >= DATE_SUB(CURRENT_DATE(), INTERVAL 1 MONTH)
  AND labels.key = 'environment'
GROUP BY
  project_name, environment, service_name
ORDER BY
  total_cost DESC;

-- Idle resource identification
WITH compute_usage AS (
  SELECT
    resource.name as instance_name,
    SUM(CASE WHEN usage.amount > 0 THEN 1 ELSE 0 END) as active_hours,
    COUNT(*) as total_hours,
    SUM(cost) as total_cost
  FROM
    `project.billing_export.gcp_billing_export_v1_XXXXXX`
  WHERE
    service.description = 'Compute Engine'
    AND DATE(usage_start_time) >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)
  GROUP BY
    instance_name
)
SELECT
  instance_name,
  active_hours,
  total_hours,
  ROUND((active_hours / total_hours) * 100, 2) as utilization_percent,
  total_cost
FROM
  compute_usage
WHERE
  (active_hours / total_hours) < 0.2  -- Less than 20% utilization
ORDER BY
  total_cost DESC;

-- Cost anomaly detection
WITH daily_costs AS (
  SELECT
    DATE(usage_start_time) as date,
    service.description as service_name,
    SUM(cost) as daily_cost
  FROM
    `project.billing_export.gcp_billing_export_v1_XXXXXX`
  WHERE
    DATE(usage_start_time) >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
  GROUP BY
    date, service_name
),
cost_stats AS (
  SELECT
    service_name,
    AVG(daily_cost) as avg_cost,
    STDDEV(daily_cost) as stddev_cost
  FROM
    daily_costs
  GROUP BY
    service_name
)
SELECT
  dc.date,
  dc.service_name,
  dc.daily_cost,
  cs.avg_cost,
  cs.stddev_cost,
  CASE
    WHEN dc.daily_cost > (cs.avg_cost + (2 * cs.stddev_cost)) THEN 'ANOMALY_HIGH'
    WHEN dc.daily_cost < (cs.avg_cost - (2 * cs.stddev_cost)) THEN 'ANOMALY_LOW'
    ELSE 'NORMAL'
  END as status
FROM
  daily_costs dc
JOIN
  cost_stats cs ON dc.service_name = cs.service_name
WHERE
  dc.daily_cost > (cs.avg_cost + (2 * cs.stddev_cost))
  OR dc.daily_cost < (cs.avg_cost - (2 * cs.stddev_cost))
ORDER BY
  dc.date DESC, dc.daily_cost DESC;
```

### Step 9.2: Resource Optimization

**Actions:**
1. Right-size GKE node pools
2. Implement cluster autoscaling
3. Configure VM auto-shutdown schedules
4. Use preemptible VMs for non-critical workloads

**Template: Resource Optimization Script**

```bash
#!/bin/bash
# resource-optimization.sh

PROJECT_ID="prod-gke-cluster"
CLUSTER_NAME="prod-gke-cluster"
REGION="us-central1"

# Enable GKE autoscaling
gcloud container clusters update ${CLUSTER_NAME} \
    --enable-autoscaling \
    --min-nodes 3 \
    --max-nodes 20 \
    --location=${REGION} \
    --project=${PROJECT_ID}

# Enable vertical pod autoscaling
gcloud container clusters update ${CLUSTER_NAME} \
    --enable-vertical-pod-autoscaling \
    --location=${REGION} \
    --project=${PROJECT_ID}

# Create preemptible node pool for batch workloads
gcloud container node-pools create batch-pool \
    --cluster=${CLUSTER_NAME} \
    --preemptible \
    --machine-type=n2-standard-4 \
    --num-nodes=2 \
    --enable-autoscaling \
    --min-nodes=0 \
    --max-nodes=10 \
    --node-labels=workload-type=batch \
    --node-taints=workload-type=batch:NoSchedule \
    --location=${REGION} \
    --project=${PROJECT_ID}

# Set up VM auto-shutdown for non-production environments
gcloud compute instances add-labels dev-instance-01 \
    --labels=auto-shutdown=true,shutdown-time=19:00 \
    --zone=us-central1-a \
    --project=${PROJECT_ID}

echo "Resource optimization configuration completed"
```

**Template: Auto-Shutdown Script for VMs**

```bash
#!/bin/bash
# vm-auto-shutdown.sh
# Run this via Cloud Scheduler daily

PROJECT_ID="prod-compute-vms"
CURRENT_HOUR=$(date +%H)
CURRENT_DAY=$(date +%u)  # 1=Monday, 7=Sunday

# Shutdown dev/staging VMs after 7 PM on weekdays
if [ "$CURRENT_HOUR" -ge 19 ] && [ "$CURRENT_DAY" -le 5 ]; then
    echo "Shutting down non-production VMs..."
    
    # Get all instances with auto-shutdown label
    INSTANCES=$(gcloud compute instances list \
        --filter="labels.auto-shutdown=true AND status=RUNNING" \
        --format="value(name,zone)" \
        --project=${PROJECT_ID})
    
    while IFS=\t' read -r NAME ZONE; do
        echo "Stopping instance: ${NAME} in ${ZONE}"
        gcloud compute instances stop ${NAME} \
            --zone=${ZONE} \
            --project=${PROJECT_ID} \
            --quiet
    done <<< "$INSTANCES"
fi

# Start VMs at 8 AM on weekdays
if [ "$CURRENT_HOUR" -eq 8 ] && [ "$CURRENT_DAY" -le 5 ]; then
    echo "Starting non-production VMs..."
    
    INSTANCES=$(gcloud compute instances list \
        --filter="labels.auto-shutdown=true AND status=TERMINATED" \
        --format="value
