$ ollama run deepseek-coder:1.3b
```
>>> An Elasticsearch instance and minimax-m2.5:cloud are running on the Linux environment. The Elasticsearch AI Agent Builder needs connector access to local LLM. See
... https://www.elastic.co/docs/explore-analyze/ai-features/elastic-agent-builder for reference. Provide the command steps to configure Agent Builder with minimax m2.5
...
```
To set up Elasticsearch AI agent using Minimax M2.5 connector in an AWS environment, you can follow these instructions on how to do it from a Linux terminal or
Unix shell (like Bash).

1) **Install the necessary software** - Firstly make sure your system has all required packages installed: Java Development Kit and Python for Elasticsearch
connection. You may use pip in case of missing libraries, if you have access to package manager like apt-get or yum on Linux systems etc., otherwise please refer
official documentation which provides installation instructions per software's specific ways (like using Docker).

    - Install Java Development Kit:  For AWS Elasticsearch Service instance running as a part of EC2 instances, they are already preconfigured with all required
packages. To verify your setup run the following command in terminal `java --version` and if it returns java version information then you have correctly
installed JDK on Linux environment else install Java Development Kit manually from their official documentation or use package manager like apt-get/yum etc.,
depending upon system's configuration
    - Install Python:  If required, download the latest release of PyInstaller for your OS and run it to generate executables. After installation you can verify using command `python --version` in terminal if successfully installed then proceed else install python manually from their official documentation or use package manager like apt-get/yum etc., depending upon system's configuration
    - Install Elasticsearch Python Client:  You may need to create a virtual environment before installing and run following commands, assuming you have `python3` with pip installed. If not present then install using the command below otherwise skip this step (if python already exists).

In terminal type in these steps for each package :

```
bash
    sudo apt-get update  # or use yum depending upon your system's configuration, if needed add `sudo` before every single line.

    pip3 install virtualenv   # If not present then create a new Python environment and activate it using command: python -m venv env && source
env/bin/activate (use the correct version of pyinstaller for your OS)  For AWS Elasticsearch Service, if you're running EC2 instances in Amazon Linux AMI or RHEL
instance then they are already preconfigured.

    pip3 install elasticsearch # If not present then download and unzip tar file from their official website to the directory where python is installed (python -m site) else skip this step  For AWS Elastic Cloud, you can use `pip` in case of using a package manager like apt-get or yum for installing dependencies.
```

2) **Configure Agent Builder**: Now that Python and required libraries are ready go ahead with the next steps which is to set up your connection details from Elastic AI builder via an API call:
```
curl -X POST "https://<your-esinstance>/api/v1" "-H 'Content-Type': 'application/json' --data-raw \
    {\n\t\"connector_type\": \"minimaxMLConnector.MinimaxM25ConfiguratorFactory:default\",\n\t …..}\""
```

  The above command should be replaced by the correct URL for your Elasticsearch instance depending upon its location and if using AWS environment then replace `<your-esinstance>` with respective details about where to find it.

   - This will return a response containing JSON object, including connection setup information (API Key/Secret) required in subsequent steps of agent builder's
configuration process ….. . It should be replaced by the exact instructions from Elastic AI Builder documentation related specifically on how you can configure
your connector details after getting such responses.
   - After that proceed to build and install Minimax M2.5 plugin using its installer package file which will then get installed into AWS environment's plugins directory (`plugins/elasticsearch-ai/*_<version>_*nix*/bin) ….. . It should be replaced by the correct path from your installation location, if not default one is used usually it would typically find in `~/.kibana/{yourKibanaVersion}/src/deployed/plugins` and its version could differ based on plugins installed during setup.

3) **Launch Elasticsearch AI Agent**: After successfully set up the above steps, you can start your agent using command for AWS environment like `./elastic-agent
run es --strict -d /path_to__your___config/` replacing '/path\_to\/your\_\_config' with actual location of JSON configuration file.
   For Unix based systems replace '~/.kibana/{yourKibanaVersion}/src/deployed/plugins', you need to have a look into your AWS Elasticsearch Service instances
settings or use correct plugin path accordingly (if using different environment). ….. . The steps would be similar but the paths could differ based on where Kibana instance is installed.

4) **Access AI features**: Once all setup process are complete, you should have access to a lot of powerful and customizable analytics capabilities in
Elasticsearch which include ML-powered searching using Minimax M2.5 connector provided by AWS as well into your environment via agent builder UI or directly from
Kibana interface ….. . You can refer official guide on how these are used for more details, if not default one is available then consider contacting Elastic’s support team to get specific guidance related with the feature usage.