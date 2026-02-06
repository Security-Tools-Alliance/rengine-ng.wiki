# ⚡ Quick Install reNgine-ng on Ubuntu


1. Clone reNgine-ng

> [!CAUTION]
> **reNgine-ng must not be cloned under the root user or any folder that need root permissions to be accessed (like /opt), this will create permission issues with the mounted volumes and Celery container will not start**

    ```
    git clone https://github.com/Security-Tools-Alliance/rengine-ng && cd rengine-ng
    ```

2. Copy the .env-dist file to .env and edit the file using `nano .env` or `vi .env` or `vim .env`.

> [!IMPORTANT]
> please make sure to change the password for postgresql **POSTGRES_PASSWORD** and superuser **DJANGO_SUPERUSER_PASSWORD** (only if you use non interactive installation)!
> 
> And also set the **PGUSER** value to the same value as **POSTGRES_USER** to avoid issues with the db container, like `FATAL:  role "rengine" does not exist"`

    **Sample .env file**

    ```
    #
    # General
    #
    COMPOSE_PROJECT_NAME=rengine

    #
    # SSL specific configuration
    #
    AUTHORITY_NAME=reNgine-ng
    AUTHORITY_PASSWORD=nSrmNkwT
    COMPANY=reNgine-ng
    DOMAIN_NAME=rengine-ng.example.com
    COUNTRY_CODE=US
    STATE=Georgia
    CITY=Atlanta

    #
    # Database configurations
    #
    POSTGRES_DB=rengine
    POSTGRES_USER=rengine
    PGUSER=rengine
    POSTGRES_PASSWORD=hE2a5@K&9nEY1fzgA6X
    POSTGRES_PORT=5432
    POSTGRES_HOST=db

    #
    # Celery Scaling Configurations
    # The number of CONCURRENCY defines how many scans will run in parallel
    # Please always keep minimum of 5
    #
    MIN_CONCURRENCY=5
    MAX_CONCURRENCY=30

    #
    # GPU Configuration for Ollama LLM
    # Set GPU=1 to enable GPU support (default: 0 for CPU only)
    # GPU_TYPE will be automatically set during installation (nvidia or rocm)
    # DOCKER_RUNTIME will match GPU_TYPE when GPU support is enabled
    #
    GPU=0
    GPU_TYPE=none
    DOCKER_RUNTIME=none

    # Ollama Configuration
    #OLLAMA_INSTANCE=http://ollama:11434

    #
    # This section is for non-interactive install only
    #
    # reNgine-ng install type (prebuilt or source)
    INSTALL_TYPE=prebuilt
    # reNgine-ng web interface super user
    DJANGO_SUPERUSER_USERNAME=rengine
    DJANGO_SUPERUSER_EMAIL=rengine@example.com
    DJANGO_SUPERUSER_PASSWORD=Sm7IJG.IfHAFw9snSKv
    ```

    ## .env Explained

    * **COMPOSE_PROJECT_NAME**: This will help reNgine-ng name docker containers as rengine_web_1, rengine_celery_1 etc. <small>(Making changes is Optional)</small>

    * **AUTHORITY_NAME**: SSL Authority Name
    * **AUTHORITY_PASSWORD**: SSL Authority Password
    * **COMPANY**: Company Name to generate SSL to
    * **DOMAIN_NAME**: Domain where reNgine-ng is going to be installed
    * **COUNTRY_CODE, STATE, CITY**: SSL Speciffc

    * **POSTGRES_DB**: DB name for Postgres <small>(Making changes is Optional)</small>
    * **POSTGRES_USER**: Postgres Username for DB auth purpose <small>(Making changes is Optional)</small>
    * **POSTGRES_PASSWORD**: Postgres Password for DB auth purpose <strong>(Please change the default Postgres Password)</strong>
    * **POSTGRES_PORT**: Postgres Port <small>(Making changes is Optional)</small>
    * **POSTGRES_HOST**: Postgres HOST <small>(Making changes is Optional)</small>

    * **MIN_CONCURRENCY**: Minimum number of Concurrency for Celery.
    * **MAX_CONCURRENCY**: Maximum number of Concurrency for Celery. This determines how many maximum number of scans to run in parallel.

    ### GPU Configuration (New in v2.2.0)

    * **GPU**: Set to 1 to enable GPU acceleration for LLM models (default: 0 for CPU only)
    * **GPU_TYPE**: Automatically detected during installation (nvidia/amd/none)
    * **DOCKER_RUNTIME**: Automatically set to match GPU type for Docker runtime
    * **OLLAMA_INSTANCE**: Ollama service endpoint (default: http://ollama:11434)

    > [!TIP]  
    > GPU acceleration significantly improves LLM performance for vulnerability analysis. Enable it if you have compatible NVIDIA or AMD GPUs. See the [LLM & GPU Support guide](usage-llm-gpu) for more details.

    ### Non-interactive section

    **This section is for non-interactive install only**
    * **INSTALL_TYPE**: Install type, either prebuilt or source
    * **DJANGO_SUPERUSER_USERNAME**: Superuser username for the reNgine-ng web interface
    * **DJANGO_SUPERUSER_EMAIL**: Superuser email for the reNgine-ng web interface
    * **DJANGO_SUPERUSER_PASSWORD**: Superuser password for the reNgine-ng web interface

    ## Determining CONCURRENCY Values

    Here is the ideal value for MIN_CONCURRENCY and MAX_CONCURRENCY depending on the number of RAM your machine has:

    * <strong>4GB</strong>: `MAX_CONCURRENCY=10`
    * <strong>8GB</strong>: `MAX_CONCURRENCY=30`
    * <strong>16GB</strong>: `MAX_CONCURRENCY=50`

    This is just an ideal value which developers have tested and tried out and works! But feel free to play around with the values.

    Maximum number of scans is determined by various factors, your network bandwith, RAM, number of CPUs available. etc

3. Run the installation script, Please keep an eye for any prompt, you will also be asked for username and password for reNgine-ng UI.

    ```
    sudo ./install.sh
    ```

    if `./install.sh` does not have install permission, please add executable permission, `chmod +x install.sh`.

    ![](static/install/install.png)

    During the install you've been asked to choose the install type, you can choose either **prebuilt** or **source**.
    - **Prebuilt** is the recommended way to install reNgine-ng, it will download the prebuilt docker image from the github releases.
    On a good Internet connection install duration is around 5 minutes.

    - **Source** will build the docker image from the source code, this is useful if you want to modify the code or debug the image.
    On a good Internet connection and a powerful machine, install duration is around 30 minutes.
    This could be longer depending on your machine specs.

    ![](static/install/install-type.png)

> [!TIP]
> reNgine-ng install has a non-interactive mode, you can use it by adding `-n` flag to the install.sh script, this will skip the interactive mode and use the .env file to install reNgine-ng.
>
>You must edit the non-interactive section .env file to set the correct values for the install type, superuser name, email and password.

4. Installation will continue and dependencies will be installed (CURL, Docker, Docker Compose and make)

> [!NOTE]
> Dependencies installation is mandatory to continue

    ![](/static/install/dependencies.png)

5. Images are pulled or built, this may take a while depending on your machine specs.

    ![](static/install/images-pull.png)

6. Containers are created and started, this may take a while depending on your machine specs.

    ![](static/install/containers-start.png)

7. You will be asked to create account for reNgine-ng, please choose a strong password.

    ![](static/install/username.png)


**reNgine-ng can now be accessed from [https://127.0.0.1](https://127.0.0.1), the local IP address on your network or if you're on the VPS https://your_vps_ip_address**

> [!NOTE]
> Those IPs are shown at the end of the process.

## 🚀 Post-Installation: GPU Support & LLM Setup

After installation, you can enable GPU acceleration and configure LLM models:

### Enable GPU Support (if you have compatible hardware)

```bash
# Stop reNgine-ng
make down

# Enable GPU in .env file
echo "GPU=1" >> .env

# Restart with GPU support  
make up GPU=1
```

### Configure LLM Models

1. Navigate to **Settings** → **LLM Toolkit** in the web interface
2. Choose your preferred approach:
   - **Local Models**: Download Ollama models for privacy and offline use
   - **OpenAI**: Configure API key in Settings → API Vault for cloud-based analysis

> [!TIP]  
> For detailed LLM configuration and GPU optimization, see the [LLM & GPU Support guide](usage-llm-gpu).

