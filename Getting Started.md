In this section, we are going discuss how to setup your local development environment. At the end of this, you will have a fully working development environment where you can start making chnages to the AppsFlyer Analytics Shiny app.

## Prerequisites
* R version 4.3.1
* Latest version of RStudio
* The `renv` package

You can use VS Code or some other IDE/Text editor in place of RStudio, but RStudio is our prefered way. And all the demonstration are going to be done in RStudio

## Installing R
The first step to create a functional development environment is to having the right version of the R interpreter installed in your development computer. It can be done in a few easy steps. But this steps may vary depending on the OS you are using.

### Windows
* You can download R version 4.3.1 from this link: [https://cran.r-project.org/bin/windows/base/R-4.3.1-win.exe](https://cran.r-project.org/bin/windows/base/R-4.3.1-win.exe).
* Once the download is complete, double click the `R-4.3.1-win.exe` file.
* It should open the installation wizard.
* If you don't know what you are doing, keep the defaults, do not change anything and finish the installation.
* To varify the installation, go to "Start" menu and search for `R 4.3.1`. You should see an application named `R 4.3.1` in the search result. If it does, you are good to go.

### Mac
* Go to this link: [https://cran.r-project.org/bin/macosx/](https://cran.r-project.org/bin/macosx/)
* Download the appropriate installer based on your device
* Once the file is downloaded, install it.
* To verify the installation, open a terminal in your mac.
* Type in the command `R` , then hit enter.
* If it does not show any error, you are good to go. You can close the terminal now.

### Linux
The installation process is a bit more involved for Linux than other operation systems. But Posit has an excellent guide on it. You can find the guide here: [https://docs.posit.co/resources/install-r/](https://docs.posit.co/resources/install-r/)

## Installing RStudio
RStudio is our preferred choice of IDE for any R related development. It provides a great experience to the developers and very easy to operate.

To download the latest version of RStudio:
* Go to [https://posit.co/download/rstudio-desktop/](https://posit.co/download/rstudio-desktop/) and download the appropriate installer based on your OS.
* Once the download is complete, double click the file to install RStudio.

## Installing `renv` Package
Once you have R and RStudio installed, it is time to install the `renv` package. Here are the steps:
* Open RStudio
* In the console, type this command: `install.packages('renv')`
* Hit enter and let it do its thing

If you successfully completed all the steps above, you now should have a fully working development environment to start contributing to AppsFlyer Analytics by Apollogrowth. Good luck!!