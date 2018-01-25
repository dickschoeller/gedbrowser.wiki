# Development Operations ([DevOps](https://en.wikipedia.org/wiki/DevOps))

We recently came across an article called [The Ten Commandments Of Continuous Delivery](https://technologyconversations.com/2017/03/06/the-ten-commandments-of-continuous-delivery/). We'll give the list of commandments here, but this is a "must read" to understand where you need to get to.

* Thou Shalt Be Agile
* Thou Shalt Refactor
* Thou Shalt Educate Everyone
* Thou Shalt Be Small
* Thou Shalt Practice TDD
* Thou Shalt Define Your CD Pipeline As Code
* Thou Shalt Have a Fast Pipeline
* Thou Shalt Consider Fixing a Failed Pipeline As Highest Priority
* Thou Shalt Run The CD Pipeline Locally
* Thou Shalt Commit Only To The Master Branch (Or Use Short-Lived Feature Branches)

Much of the tooling described here helps to further the goals of CD.

## Issue management<a name="issues"/>

We have not settled on an issue management tool. We were using [Overv.io](https://overv.io/) before we discovered the [projects](https://github.com/dickschoeller/gedbrowser/projects) tool in GitHub. Both tools provide a task board interface to the [issues](https://github.com/dickschoeller/gedbrowser/issues) in your GitHub repository. We are currently using both. This results in some duplication of effort, but we get benefits from the different perspectives the tools bring to the task.

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/overvio.png) Overv.io<a name="overvio"/>

> Agile project management for modern teams who love GitHub

In the [Overv.io board for this project](https://overv.io/dickschoeller/gedbrowser/) you will find the issues spread across a number of identified [milestones](https://github.com/dickschoeller/gedbrowser/milestones). The columns in the task board are tied to a combination of the statuses of issues and labels on the issues. To the default set of columns, we have added the column **Blocked**.

There are some automatic behaviors that are particularly nice with [Overv.io](https://overv.io/). Manual and hook operations result in adding and removing labels to identify the progress of issues. Moving an issue from 
**New** to **In progress** in the UI adds the **In progress** label to the issue. GitHub will automatically change the status of an issue to closed when an appropriately tagged pull request is merged. [Overv.io](https://overv.io/) recognizes that change and removes the **In progress** label from the issue, moving it to the **Closed** column.

There are some missing capabilities in [Overv.io](https://overv.io/). There is no connection to [GitHub releases](https://github.com/dickschoeller/gedbrowser/releases) only to [GitHub milestones](https://github.com/dickschoeller/gedbrowser/milestones). Also, whatever data that is used by [GitHub projects](https://github.com/dickschoeller/gedbrowser/projects) to manage workflow, is not visible to [Overv.io](https://overv.io/).

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/github-24.png) GitHub project boards<a name="projectboards"/>

> Project boards on GitHub help you organize and prioritize your work. You can create project boards for specific feature work, comprehensive roadmaps, or even release checklists. With project boards, you have the flexibility to create customized workflows that suit your needs.

[GitHub project boards](https://help.github.com/articles/about-project-boards/) are a built-in feature of [GitHub](https://github.com). The board is reachable directly in the web site for your repository. As you can see from [one of our project boards](https://github.com/dickschoeller/gedbrowser/projects/9), we have implemented a similar set of 4 columns to what we have in [our overv.io board](https://overv.io/dickschoeller/gedbrowser/).

The major advantages of [GitHub project boards](https://help.github.com/articles/about-project-boards/) are the direct integration with the [GitHub](https://github.com/) UI, pull-request management and cross repository projects. We don't make use of cross repository projects. Being able to see active pull requests in the context of a task board can be valuable, but it isn't a deal breaker. Having project visibility directly in [GitHub](https://github.com/) is the greatest current value.

Major disadvantages of [GitHub project boards](https://help.github.com/articles/about-project-boards/) are the lack of automation and the poor behavior of filtering. It should be the case that the filter ```no:project``` would show you only those items not already in another project. That does not seem to work. So finding things to include in your project can be difficult. Having become accustomed to the automated movement of issues through [overv.io](http://overv.io) based on pull-request successes, the absence of that feature is something we notice.

We suspect that over time better integrations among [projects](https://github.com/dickschoeller/gedbrowser/projects), [milestones](https://github.com/dickschoeller/gedbrowser/milestones) and [releases](https://github.com/dickschoeller/gedbrowser/releases) should occur, which would make this the killer functionality. If improved workflow automation were included, that would be even better. :smile:

## Builds<a name="builds"/>

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/travis-ci-25.png) Travis CI<a name="travis-ci"/>

> Test and Deploy with Confidence. Easily sync your GitHub projects with Travis CI and you’ll be testing your code in minutes!

[Travis-CI](https://travis-ci.org/) is a powerful, cloud based, continuous integration service.

[Our Travis job](https://travis-ci.org/dickschoeller/gedbrowser) can be found here.

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/jenkins-25.png) Jenkins<a name="jenkins"/>

> The leading open source automation server, Jenkins provides hundreds of plugins to support building, deploying and automating any project.

[Jenkins](https://jenkins-ci.org/) is a very powerful continuous-integration system. It is not, by default, cloud hosted. That means that we have to manage the build server, but it also means that we have very fine control over jobs run there.

We would rather go completely to cloud based DevOps, but we continue to use this [Jenkins server](https://www.schoellerfamily.org/jenkins) to run build jobs. The results of some of our testing and SCA tooling, especially [FindBugs](#findbugs), are not readily viewable in the context of our [Travis-CI job](https://travis-ci.org/dickschoeller/gedbrowser). Those tools have very nice [graph and table views in Jenkins](https://www.schoellerfamily.org/jenkins/view/Dashboard/).

## Quality<a name="quality"/>

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/codeclimate-25.png) Code Climate<a name="codeclimate"/>

> Code Climate monitors the health of your code, from your command line to the cloud, so you can fix issues sooner and ship better code, faster.

[Code Climate](https://codeclimate.com/) is a cloud based source code analysis (SCA) system, that works using plugins for a variety of different SCA tools, including [Checkstyle](#checkstyle) and [PMD](#pmd). The analysis is directly launched through a hook to the [GitHub](https://github.com/) repository. You can look at the reports and the state of our repository [here](https://codeclimate.com/github/dickschoeller/gedbrowser). Our [configuration file](https://github.com/dickschoeller/gedbrowser/blob/development/.codeclimate.yml) contains the complete set of analyses configured in our project.

[Code Climate](https://codeclimate.com/) does not have an integration with [FindBugs](#findbugs). Because [FindBugs](#findbugs) works with byte code, it is unlikely to in the foreseeable future.

For more discussion of some of our choices for configuring Code Climate, [read here](https://github.com/dickschoeller/gedbrowser/wiki/Code-Climate-Configuration)

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/codebeat-25.png) Codebeat<a name="codebeat"/>

> Codebeat provides automated code review and supports many programming languages. It will help you prioritize issues and identify quick wins in your web and mobile applications.

[Codebeat](https://codebeat.co/) is an idiosyncratic static code analysis (SCA) tool. It has its own ideas about quality. But they are very useful, so we have [our own Codebeat integration](https://codebeat.co/projects/github-com-dickschoeller-gedbrowser-development) set up to make use of that analysis.

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/checkstyle-24.png) Checkstyle<a name="checkstyle"/>

> Checkstyle is a development tool to help programmers write Java code that adheres to a coding standard. It automates the process of checking Java code to spare humans of this boring (but important) task. This makes it ideal for projects that want to enforce a coding standard.
>
> Checkstyle is highly configurable and can be made to support almost any coding standard.

We use [Checkstyle](http://checkstyle.sourceforge.net/) in several different ways, from [Eclipse](https://eclipse.org), from [Maven](https://maven.apache.org) and in [Code Climate](#codeclimate). In addition, we use a [Jenkins](#jenkins) plugin to display [Checkstyle](http://checkstyle.sourceforce.net) results from the builds.

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/pmd-24.png) PMD<a name="pmd"/>

> PMD is a source code analyzer. It finds common programming flaws like unused variables, empty catch blocks, unnecessary object creation, and so forth. It supports Java, JavaScript, Salesforce.com Apex and Visualforce, PLSQL, Apache Velocity, XML, XSL.
>
> Additionally it includes CPD, the copy-paste-detector. CPD finds duplicated code in Java, C, C++, C#, Groovy, PHP, Ruby, Fortran, JavaScript, PLSQL, Apache Velocity, Scala, Objective C, Matlab, Python, Go, Swift and Salesforce.com Apex and Visualforce.

We use [PMD](https://pmd.github.io/) in several different ways, from [Eclipse](https://eclipse.org), from [Maven](https://maven.apache.org) and in [Code Climate](#codeclimate). In addition, we use a [Jenkins](#jenkins) plugin to display [PMD](https://pmd.github.io/) and [CPD](https://pmd.github.io/pmd-5.7.0/usage/cpd-usage.html) results from the builds.

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/findbugs-24.png) FindBugs<a name="findbugs"/>

> FindBugs is a program which uses static analysis to look for bugs in Java code.
> 
> FindBugs requires JRE (or JDK) 1.7.0 or later to run. However, it can analyze programs compiled for any version of Java, from 1.0 to 1.8.

Much like [PMD](#pmd) and [Checkstyle](#checkstyle), we use [FindBugs](http://findbugs.sourceforge.net/) in a few different ways, from [Eclipse](https://eclipse.org), from [Maven](https://maven.apache.org) and with a [Jenkins](#jenkins) plugin to display results from the builds.

It is not supported for use in [Code Climate](#codeclimate). 

Of the static code analyzers that we use, [FindBugs](http://findbugs.sourceforge.net/) is the most likely to point out problems that are real, immediate bugs in the code.

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/versioneye-25.png) VersionEye<a name="versioneye"/>

> VersionEye notifies you about security vulnerabilities, license violations and out-dated dependencies in your Git repositories.

[Our VersionEye project](https://www.versioneye.com/user/projects/58987dc1f55eb2003257f7bd?child=summary#tab-dependencies).

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/junit-25.png) JUnit<a name="junit"/>

> JUnit is a simple framework to write repeatable tests. It is an instance of the xUnit architecture for unit testing frameworks.

All of our testing is driven with [JUnit](http://junit.org/junit4/) from [Maven](https://maven.apache.org). This includes both unit and integration tests. We currently treat [Selenium](#selenium) tests as integration tests. All others are run in the unit test phase.

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/selenium-25.png) Selenium<a name="selenium">

> Selenium automates browsers. That's it! What you do with that power is entirely up to you. Primarily, it is for automating web applications for testing purposes, but is certainly not limited to just that. Boring web-based administration tasks can (and should!) also be automated as well.
>
> Selenium has the support of some of the largest browser vendors who have taken (or are taking) steps to make Selenium a native part of their browser. It is also the core technology in countless other browser automation tools, APIs and frameworks.

We use [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver/) for UI automation testing.

### ![](https://github.com/dickschoeller/gedbrowser/blob/development/images/coveralls-25.png) Coveralls<a name="coveralls"/>

[Coveralls](https://coveralls.io/github/dickschoeller/gedbrowser) helps you deliver code confidently by showing which parts of your code aren’t covered by your test suite.

### [![](https://github.com/dickschoeller/gedbrowser/blob/development/images/saucelabs-25.png) Sauce Labs](https://saucelabs.com/open_sauce/user/dickschoeller) cross-browser testing<a name="saucelabs"/>

[![Build Status](https://saucelabs.com/browser-matrix/dickschoeller.svg)](https://saucelabs.com/beta/builds/171405c4427a4ee88921ca2474844e76)

## Distribution<a name="distribution"/>

### [![](https://github.com/dickschoeller/gedbrowser/blob/development/images/nexus-25.png) OSS Nexus Repository](https://oss.sonatype.org/) Java build artifact repository<a name="nexus"/>

### [![](https://github.com/dickschoeller/gedbrowser/blob/development/images/docker-25.png) Docker Hub](https://hub.docker.com/r/dickschoeller/) docker image repository<a name="docker"/>
