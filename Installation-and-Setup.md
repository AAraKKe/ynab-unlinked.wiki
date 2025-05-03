# Installation and Setup

In this page we will go through everything you need to get YNAB Unlinked working.

## Pre-requisites

YNAB Unlinked is a Python CLI built with [Typer](https://typer.tiangolo.com/). In order to be able to run it, you would need [Python](#python) installed on your system and [Hatch](#hatch) to run the tool.

You will also need a [YNAB API](#ynab-api-key) Key to be able to connect to YNAB.

### Python

Since we are using Hatch to manage the environments we are going to use to run the tool, having Python installed in your system is enough, since this won't interfere with the system installation. However, you are free to use any Python environment you like.

To validate you have Python on your system, run

```bash
python --version
```

You should get an output similar to

```txt
Python 3.13.1
```

The specific version might vary in your system. If you get an error saying that Python is not found, download the latest version from the [official python download page](https://www.python.org/downloads/).

Once installed ensure you have python by running the commands above.

### Hatch

[Hatch](https://hatch.pypa.io/latest/) is used as the packagin tool and to manage virtual environments within the project. Follow the [installation guide](https://hatch.pypa.io/latest/install/) from the Hatch website.

Once installed try running

```bash
hatch --version
```

You should get an output similar to

```txt
Hatch, version 1.14.0
```

Although the specific verison might vary since the time this guide was written.

### YNAB API Key

YNAB provides an API that can be used to interact with YNAB and this is what YNAB unlinked uses to create and update transactions. Follow the steps below to get the key:

1. Sign in to the [YNAB web app](https://app.ynab.com/settings) and go to the _Account Settings_ page and then to the _Developer Settings_ page.
2. Under the _Personal Access Tokens_ section, click _New Token_, enter your password and click _Generate_ to get an access token.
3. Store this token securely to be used later.

## Setup YNAB Unlinked

To start using YNAB Unlinked the first step is to clone the repo within your prefered folder.

```bash
git clone git@github.com:AAraKKe/ynab-unlinked.git && cd ynab-unlinked
```

Now that you are in the root of the repo, keep your API key at hand, and execute:

```bash
hatch run yul setup
```

This process will request the api key and will ask you what is the budget you want to manage through YNAB Unlinked.


