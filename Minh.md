# Weekly Reports # 
April 01 - 07

* https://docs.google.com/document/d/1P5l-EmzhRSm4P-r11atwtDKQ26ifjOe_57JkJWtWbmM/edit#

# Weekly Reports # 
March 20 - 31

* Writing code (local class), to perform parametric problem. Read all files in problem folder, and replace parameters with values, and make new folder contains all new files. --> This folder is ready for server represent to student as normal problem.

* Create Sample for parametric problem

* Build local server / Eclipse + Glassfish (issue).

# Weekly Reports # 
March 13 - 20

* Steps to clone Branch to local and work on MinhMinh branch, then push to branch
```
#!java
hg clone https://MinhMinh@bitbucket.org/cayhorstmann/codecheck
cd codecheck/
hg pull && hg update MinhMinh
hg branch --> check if I am on MinhMinh

hg push --> push to MinhMinh branch on server
```
* Update Java 8 on cs35
* Setup a wrong code on cs35
* Copy BlueJ code to codecheck


# Weekly Reports # 
March 4

 * [Parametric Problems](ParametricProblems)

# Weekly Reports # 
Dec 19 - Dec 23

* Code is updated in Bitbucket (Branch MinhMinh)
* Successesfully build codecheck.jar (Checker for Junit & checkstyle)
* Could not run codecheck.jar (The UI displayed even running codecheck.jar with arguments)

# Weekly Reports # 
Nov 22 - Dec 6

* Integrate all part of JUnit. 
* Run JUnit with @BeforeTest to make instance of testing class.
* Re-factor the code. 
* http://go.code-check.org/codecheck/files/131206215018vi376tnb2na4gzvtpf7hnd5
  Follow instruction for Unit Tests, the system requires main method in solution file 


# Weekly Reports # 
Nov 14 - Nov 21

* Compile *.java with junit.jar
* Run JUnit class
* Build server 
* Not integrate as a complete program. 


# Weekly Reports # 
Oct 31 - Nov 07

* Run JUnit from command line --> Good
* Run JUnit with Process in Java --> Did not see the result. Debugging.
* Run JUnit with ClassLoad --> Not implemented

# Weekly Reports # 
Oct 23 - Oct 30 

* Meet up with Kiet to learn about building server and sharing experience with Eclipse IDE (Debuger)
* Build JUnit test case
* Set up server cs35.cs.sjsu.edu
  - Install Java: (http://askubuntu.com/questions/197248/java-on-ubuntu-server-12-04)
  
```
#!java

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java7-installer
```

  - Install GlassFish 4:
    wget http://download.java.net/glassfish/4.0/release/glassfish-4.0.zip
 
  - Install Git & Mecurial: (https://confluence.atlassian.com/pages/viewpage.action?pageId=269982882)
   

# Weekly Reports # 
Sep 12 - Sep 19 

QUESTIONS:

* Got this error: "class java.nio.file.NoSuchFileException /data/temp/ext" when trying submit problem in local server

* Don't know the url to access server on cs32.cs.sjsu.edu. GlassFish is running.


# Weekly Reports # 
Sep 04 - Sep 11 

* Find out: fork vs branch on bitbucket. Fork is selected at this moment. 

* Create a problem on codecheck: http://code-check.org/codecheck/files/13090918199024351137909238403

* Successfully run CheckStyle in CodeCheck project. Output to text file and disable System.exit by using StudentSecurityManager. 

** TARGET **:

* Integrate CheckStyle in CodeCheck: Need to understand code more deeply first. 

* Run jar file (additional library) with student's solution in CodeCheck: researching...

** QUESTIONS:**

* Generate key for each problem: Not clear enough


# Weekly Reports #
Aug 25 - Sep 03

* Build server: Still get the warning while running Ant. 

* Codecheck: Got error when place code in Eclipse. Could not figure out the issue.
Description	Resource	Path	Location	Type
Access restriction: The constructor BASE64Encoder() is not accessible due to restriction on required library /usr/local/java/jdk1.7.0_25/jre/lib/rt.jar	HTMLReport.java	/codecheck/src/com/horstmann/codecheck	line 175	Java Problem

* Reading source code of codecheck
* Stylecheck: not integrate into codecheck yet
* MOSS: not started yet



# Weekly Reports #
# **CS297 Proposal: Adding Code Evaluation Tools to the Code-check Autograder** #

Minh H Dang
minhdanghuu@gmail.com


## **Advisor:** ##
Dr. Cay Horstmann (email: cay.horstmann@sjsu.edu)


## **Description:** ##
Codecheck is a “convention over configuration” unit test library for evaluating student programs.  The current version of codecheck has the ability to provide feedback about the correctness of solutions. Getting a right answer does not guarantee student to becomes to a good coder. There are many other aspects to consider such as coding style, comments, naming of variables or classes, redundant code or duplicate code, … One goal of this project is to enhance codecheck so it can evaluate how student program follows coding standard as defined by instructor. 

From perspective of instructor, he also wants to know if student has violated plagiarism. So another goal of this project to check plagiarism and to differentiate the student’s solution. 

The current well-known tool for checking coding style of Java is CheckStyle. It is a development tool to help programmers write Java code that adheres to a coding standard. My goal is to integrate this tool to Codecheck with provided checking rules from default or from each instructors. This makes it ideal for Codecheck that want to enforce student to write code standardly. 

To prevent plagiarism, Codecheck either integrate with one of current tools like Moss or will implement its own solution. 

In conclusion, the focus of this project will focus on both needs of students and instructors by enhancing coding style check and preventing plagiarism. 

## **Proposed Schedule:** ##

* Week 1: Integrate Checkstyle to Codecheck
* Week 2: Tool to build coding rule for instructor 
* Week 3: Tool to build coding rule for instructor  (Cont)
* Week 4: Research on current code check system (Web-cat)
* Week 5: Research on plagiarism checking: methods, domain, ...
* Week 6: Proposal the suitable solution
* Week 7: Implement plagiarism checking feature
* Week 8: Implement plagiarism checking (Cont)
* Week 9: Research on generate a dynamic problem for each student
* Week 10: Research on generate a dynamic problem for each student (Cont)
* Week 11: Proposal the solution for generate dynamic problem
* Week 12: Implement generate dynamic problem feature
* Week 13: Deliverable 1: codecheck with all proposal features
* Week 14: Work on CS-297 report.
* Week 15: Work on CS-297 report.
* Week 16: Deliverable 2: Finalize and submit CS-297 report.

## **Deliverables:** 
The following will be delivered by the end of CS297:

1. Codecheck with integrated Checkstyle 
1. Some checkstyle rules for default
1. Codecheck with plagiarism checking feature
1. Codecheck with generate dynamic problem feature
1. CS297 Report

##**References:**##
* Saul Schleimer, Daniel S. Wilkerson, and Alex Aiken. 2003. Winnowing: local algorithms for document fingerprinting. In Proceedings of the 2003 ACM SIGMOD international conference on Management of data (SIGMOD '03). ACM, New York, NY, USA, 76-85. 

* Brenda S. Baker. On ﬁnding duplication and near-duplication in large software systems. In L. Wills, P. Newcomb, and E. Chikofsky, editors, Second Working Conference on Reverse Engineering, pages 86–95, Los Alamitos, California, 1995. IEEE Computer Society Press.
 
* Brenda S. Baker and Udi Manber. Deducing similarities in java sources from bytecodes. In Proc. of Usenix Annual Technical Conf., pages 179–190, 1998.
 
* Sergey Brin, James Davis, and Hector Garc ´ ´ıa-Molina. Copy detection mechanisms for digital documents. In Proceedings of the ACM SIGMOD Conference, pages 398–409, 1995.
 
* Codecheck, http://horstmann.com/codecheck/
* Checkstyle, http://checkstyle.sourceforge.net/
* Moss, http://theory.stanford.edu/~aiken/moss/
* JPlag, https://jplag.ipd.kit.edu/
* Web-CAT, http://web-cat.org/



## Week from Jul 01 to Jul 15 ##
* Read checkstyle 
* Meet up with Kiet to sync up with project 
* Successfully run codecheck locally 

## Week from May 28 to Jun 31 ##
* Busy on work, did not do anything much on project

## Week from May 21 to May 27 ##

* Setup Mercurial and clone successfully (1 hour)
* Read research papers (May 27, 2 hours)
* Read the codecheck authoring (May 27, 1 hour)
* Played with horstmann.com/codecheck (May 28, 3 hours)