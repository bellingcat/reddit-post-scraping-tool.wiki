### Note
> The program has both CLI and GUI variants
## Installing the CLI
#### Note
> The cli is cross-platform and in order to use it, you will need to have Python installed on your system
### Install from [PyPI](https://pypi.org/project/reddit-post-scraping-tool)
```
pip install reddit-post-scraping-tool
```
or 

```
pip install rpst
```

### Install the dev version from [Dev branch](https://github.com/bellingcat/reddit-post-scraping-tool/tree/dev)
#### Note
> The dev version might be unstable
```
pip install git+https://github.com/bellingcat/reddit-post-scraping-tool.git@dev
```

### Usage

```
rpst --keyword [keyword] --subreddit [subreddit name (without 'r/')]
```

### Optional arguments
| Option       | Argument    | Choices    | Usage     |
| -------------|:-----------:|-----------:|:---------:|
| -l/--listing | LISTING     | [controversial, hot, best, new, rising]  |  listing: controversial, hot, best, new, rising (default: top)  |
| -c/--limit   | NUMBER      | 1-100      |  results limit (default: 10)|
| -t/--timeframe| TIMEFRAME  | [hour, day, week, month, year]           |  timeframe: hour, day, week, month, year (default: all) |
| --json |      |   |  Specify to write found posts to a json file  |
| --csv |      |   |  Specify to write found posts to a csv file  |
| -d/--debug |      |   |  enable debug mode (show network logs)  |


## Setting up the GUI
#### Note
> The GUI is only available for Windows systems

### Prerequisites
* **.NET 6.0 or later**

### 1. Download the GUI from the releases page

You can download the latest release of the GUI [here](https://github.com/bellingcat/reddit-post-scraping-tool/releases/latest)


### 2. Extract the downloaded `.zip`
![2023-08-31_21-09](https://github.com/bellingcat/reddit-post-scraping-tool/assets/74001397/9f38d10e-b28d-43e2-a47b-90275940f756)


### 3. Run the binary
Once extracted, you can then run the program by double clicking on a binary named `RPST.exe`
![2023-08-31_21-09_1](https://github.com/bellingcat/reddit-post-scraping-tool/assets/74001397/6414e6d0-af21-4790-a431-5cf3378f30e5)


