# 🐬 MySQL with Docker Compose — CMD Cheat Sheet

A complete reference for spinning up, managing, and interacting with a local **MySQL 8.0** instance using Docker and Windows Command Prompt (CMD).

---

## 📁 1. Project Setup (`docker-compose.yml`)

Create a folder for your database, save the following as **`docker-compose.yml`**, and open **CMD** inside that folder.

```yaml
services:
  mysql-db:
    image: mysql:8.0
    container_name: my-mysql-container
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: practice_db
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

> **Connection Details:**
> * **Host:** `localhost` or `127.0.0.1`
> * **Port:** `3306`
> * **User:** `root`
> * **Password:** `root`
> * **Default Database:** `practice_db`

---

## 🚀 2. Container Lifecycle Commands

Run these inside the folder containing your `docker-compose.yml` file:

* **Start MySQL in the background (Detached mode):**
  ```cmd
  docker compose up -d
  ```
* **Check if MySQL is running:**
  ```cmd
  docker compose ps
  ```
* **View live server logs (Press `Ctrl + C` to exit logs):**
  ```cmd
  docker compose logs -f
  ```
* **Restart the MySQL container:**
  ```cmd
  docker compose restart
  ```
* **Stop & remove the container (Keeps your saved database data):**
  ```cmd
  docker compose down
  ```
* **Stop & WIPE all saved data (Complete factory reset):**
  ```cmd
  docker compose down -v
  ```

---

## 💻 3. Accessing the MySQL Shell

* **Open interactive MySQL CLI (Enter password `root` when prompted):**
  ```cmd
  docker exec -it my-mysql-container mysql -u root -p
  ```
* **Jump directly into your `practice_db` database:**
  ```cmd
  docker exec -it my-mysql-container mysql -u root -proot practice_db
  ```
* **Exit the `mysql>` shell back to Windows CMD:**
  ```sql
  EXIT;
  ```

---

## 📦 4. Import & Export `.sql` Files via CMD

* **Import a local `.sql` file into `practice_db`:**
  ```cmd
  docker exec -i my-mysql-container mysql -u root -proot practice_db < backup.sql
  ```
* **Export / Backup `practice_db` to a local `.sql` file:**
  ```cmd
  docker exec my-mysql-container mysqldump -u root -proot practice_db > backup.sql
  ```

---

## 🛠️ 5. Quick Troubleshooting

* **Check all running Docker containers on your PC:**
  ```cmd
  docker ps
  ```
* **Check if port `3306` is already occupied by another local MySQL service:**
  ```cmd
  netstat -ano | findstr :3306
  ```
* **Open a Linux bash shell inside the container (if needed):**
  ```cmd
  docker exec -it my-mysql-container bash
  ```

