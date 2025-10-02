🪸 CockroachDB Local Cluster with Docker & Rancher Desktop

This guide walks you through installing Rancher Desktop, setting up a CockroachDB cluster using Docker Compose, initializing it, and running the MovR demo workload.

📦 Prerequisites

Install Rancher Desktop:
👉 Rancher Desktop Download

Refer to Cockroach Labs official quickstart:
👉 CockroachDB Local Cluster in Docker (Windows)

🚀 Start the Cluster

Run the following to bring up the cluster:

docker compose up -d

🔑 Initialize the Cluster

Run the cluster init command from inside the container:

docker exec -it deployment-roach1-1 \
  ./cockroach init --insecure --host=roach1


deployment-roach1-1 → container name

roach1 → pod/hostname

🛠️ Load the MovR Demo Database

Initialize MovR workload:

docker exec -it roach1 \
  ./cockroach workload init movr \
  'postgresql://root@roach1:26257?sslmode=disable'

📋 Useful Commands

Cluster lifecycle:

docker compose down         # Stop cluster
docker compose up -d        # Restart cluster


Container access:

docker exec -it roach1 bash   # Get shell into roach1 container


Cluster monitoring:

docker stats


Volumes & networks:

docker volume --help
docker volume delete roach1
docker volume rm roach1 roach2 roach3

docker network --help
docker network rm roachnet


Cluster re-initialization:

docker exec -it deployment-roach1-1 ./cockroach init --insecure --host=roach1


✅ With this setup, you’ll have a running CockroachDB cluster locally, with MovR demo data preloaded for testing queries and workloads.