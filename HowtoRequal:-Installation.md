## How to install ReQual
To use requal, you need to have the[ R language](https://www.r-project.org/) installed and running on your machine. You will also need a web browser with JavaScript support (i.e. any of the standard issue browsers like Firefox, Chrome, or Safari).

## Windows (via R console)
**Step one**. Instal R. Go to https://cran.r-project.org/bin/windows/base/ and click on Download R for Windows. Download the file and run it.

## image 1

During installation you can agree with all default options or customise the installation according to your needs. When completed, launch R from the Windows menu. You will see the R console.

## image 1

**Step two.** Install ReQual. Go to _https://github.com/RE-QDA/requal/releases_

Click on the newest release (0.5.4) and then scroll down at the bottom of the table, download the compressed package, e.g. requal_0.5.4.tar.gz

## image 1

In the R console, install the remotes package by `running install.packages("remotes")` command.

## image 1

If a dialog box appears, click on yes or customise the installation.
Install the requal package by running `remotes::install_local(file.choose())` and selecting the downloaded release file on your hard-drive.

## image 1

The installation may take a few minutes as it is necessary to download and install several packages. After the installation, the last line reads: _* DONE (requal)_

**Step three.** Launch ReQual from the R console with the following command: `requal::run_app(options = list("launch.browser"))`

## Windows (via RStudio)

**Step one.** Instal R. Go to _https://cran.r-project.org/bin/windows/base/_ and click on `Download R for Windows`. Download the file and run it.

## image 1

During installation you can agree with all default options or customise the installation according to your needs. 

**Step two.** Install RStudio. Go to [www.rstudio.com](http://www.rstudio.com/) and download a free desktop version.

## image 1

Once downloaded, install Rstudio and launch it.

**Step three.** Install ReQual. Go to _https://github.com/RE-QDA/requal/releases_
Click on the newest release (0.5.4) and then scroll down at the bottom of the table, download the compressed package, e.g. requal_0.5.4.tar.gz

## image 1

In the RStudio console, install the remotes package by running `install.packages("remotes") `command.
Next, install the requal package by running `remotes::install_local(file.choose())` and selecting the downloaded release file on your hard-drive.


## image 1

If you are asked to update packages, update All (enter 1). 

## image 1

The installation may take a few minutes as it is necessary to download and install several packages. After the installation, the last line reads: _* DONE (requal)_

**Step four.** Launch ReQual from the RStudio console with the following command: `requal::run_app(options = list("launch.browser"))`

## image 1
