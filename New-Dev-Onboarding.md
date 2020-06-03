# Tech Stack
This repo primarily uses the following tech stack:
- Language
  - Python3 (3.6 and above, preferably 3.7.5 and above) as the general programming language for development and scripting
- Web framework
  - Django 3.0.6+ as the web API framework
- CI/CD pipeline
  - Jenkins
- Deployment
  - Docker for the containerization
  - Kubernetes for container orchestration and deployment
- Database
  - PostgreSQL for general database
  - TimeScale for time-series database (TSDB)

# Development in Python
## TL;DR
- Use Python3.7.5 for development and production
- Use virtual environment for local development (e.g. [virtualenv](https://virtualenv.pypa.io/en/latest/))
- Use [pip3](https://pip.pypa.io/en/stable/) for dependency management
- Follow [PEP8](https://www.python.org/dev/peps/pep-0008/) for coding styles

## Version
- In principle, use 3.7.5
- Experiments on newer versions for recent features are welcome
- 3.6.9 is also acceptable since it is the default on Ubuntu 18.04 and the [NoisePage](https://github.com/cmu-db/terrier) testing scripts are also run with such version
- **No Python 2 any more**

## Virtual Environment
- [Why to use virtual environment in Python?](https://realpython.com/python-virtual-environments-a-primer/)
- How to set up a virtual environment with virtualenv
  - [Ensure you have Python3.7.5 on your mac](https://docs.python-guide.org/starting/install3/osx/)
  - [Ensure you have pip3 on your mac](https://docs.brew.sh/Homebrew-and-Python)
  - Install virtualenv: `pip3 install virtualenv`
  - Create a virtual environment: `virtualenv env -p $(which python3.7)`
  - Enter the virtual environment: `source env/bin/activate`
  - Install the dependencies (if any): `pip3 install -r requirements.txt`
  - Exit the virtual environment: `deactive`

## Lint and Coding Styles
- Follow [PEP8](https://www.python.org/dev/peps/pep-0008/)
  - Luckily, there are some tools can help you to conform your code to [PEP8](https://www.python.org/dev/peps/pep-0008/)
  - [Yapf](https://opensource.google/projects/yapf) (I have already added this in the `requirements.txt`, which you should have it upon installing the dependencies).
- Use [Pylint](https://www.pylint.org/) to conduct static analysis for your code (I have already added this in the `requirements.txt`, which you should have it upon installing the dependencies).

