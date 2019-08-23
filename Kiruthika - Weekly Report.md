# Weekly Reports #

**[01-08-14 to 01-21-14]**

- Have made the suggested modifications to the report. The final copy of report can be downloaded from the below link.

    [Link to CS297 Report](https://drive.google.com/file/d/0B8IJcoLbOSg8QnJPc0pVT0pOZDg/edit?usp=sharing)

**[12-18-13 to 01-07-14]**

- Tried clustering for a much more complex program. The clustering result can be found in the below link:
 
    [Link to complex program clustering](https://bitbucket.org/kiruthi/cs297/commits/d0e8138a04d80c5a9c23401cab7ada8f79baa902)

- Completed CS297 report. Report can be downloaded from the below link.

    [Link to CS297 Report](https://bitbucket.org/kiruthi/cs297/src/020eee31f0318da8d06295f9c75afd3948238464/CS297-Report/?at=default)


**Week 17 [12-14-13 to 12-17-13]**

- Have inserted all the JAVA files in MySQL. It takes more or less the same time as MongoDB to run a search query.
- Working on CS297 report.

**Week 17 [12-03-13 to 12-11-13]**

- Inserted all the reports in MongoDB. I got error for the below list of files due to size I guess. Have not investigated the problem more.

      [Link to files that errored out](https://bitbucket.org/kiruthi/cs297/wiki/List%20of%20files%20that%20error%20out%20while%20inserting%20in%20MongoDB)

- Divided the programs based on their problem and have clustered them using both the downloaded code and Jonathan's code. Results can be found in the below link:

      [Link to clustering based on problem](https://bitbucket.org/kiruthi/cs297/src/4e6388adc8e38f11bc4228038ecff653cb57534e/Cluster/?at=default)

- Was not able to resolve the error in postgres installation. I am not able to change the data directory in postgres. If I change the data directory, then I am not able to start postgres. I was not able to resolve that issue.
- As an alternative I have installed MySQL. Was able to change the data directory and start MySQL service without any problem.
- Have triggered a script to insert only JAVA files in MySQL.
- Not inserting the report files as of now as I was getting some SQL query suntax exception in the report files. Should investigate what special character was causing that problem. Once I resolve that will insert report files too.

**Week 16 [11-26-13 to 12-02-13]**

- Finally inserted all the documents in MongoDB.
- Tried a search on filename pattern and it took 2-3 secs to print the results.
- Tried a search on contents of the file and it took around 10 secs to print the results.
- Installed postgres sql server and client. Still working on inserting all the documents in postgres.
- Jonathan's code to find edit distance is working.
- Wrote a script to find the edit distance between all the 408 test files. 
- Found out that Jonathan's code to find edit distance is faster than the one I downloaded from internet.
- Clustered programs based on edit distance calculated by Jonathan's code.
- For threshold value of 15, I get 17 clusters and 44 outliers (which is almost the same as the downloaded code 18 clusters and 40 outliers).


**Week 15 [11-12-13 to 11-18-13]**

- Figured out the reason for segmentation fault. It was because of the format of the JSON I am building. If I convert the AST to JSON manually by hand it works fine. 
- I tried validating the generated JSON using an online validation tool. The validation was succesful. So not sure of the problem. Trying to figure out the cause 
- Wrote a script to read all files and insert the contents as a string in MongoDB.
- But it was inserting only 53000 documents. Figuring out the cause.


**Week 14 [11-05-13 to 11-11-13]**

- Spoke with Tina. She said her code will work good mostly for programs from same assignments. Also she asked me to remove the comments from code and to test it. 
- Installed netbeans IDE for C++. But was not able to debug it.
- Wrote a program to find clustering using the centroid approach as discussed in the last session.
- I got 18 clusters for threshold of 15. Also I had 40 outlier programs.
- Developed a front end to show the clustering results on the screen.


**Week 13 [10-29-13 to 11-04-13]**

- Followed the below algorithm to cluster the programs based on edit distance.

     [Link to algorithm](https://bitbucket.org/kiruthi/cs297/wiki/Algorithm%20to%20cluster%20programs%20based%20on%20edit%20distance)

- Got 50 clusters for 407 files with threshold value as 15. And the clusters are reasonable.
- Number of clusters are reduced by increasing the threshold value.
- Results with threshold value as 15 is given in the below link.

      [Cluster results based on edit distance with threshold value 15](https://bitbucket.org/kiruthi/cs297/src/ac4d5947ab531dc377df3a2622c494b8954105e4/Cluster_Download?at=default)

- With threshold value as 30, number of clusters reduced to 28. Results can be found in below link.

      [Cluster results based on edit distance with threshold value 30](https://bitbucket.org/kiruthi/cs297/src/e06e5fa0b9551132c8aae9a5ec9a4c0e6bda5e36/Cluster_Download?at=default)


**Week 12 [10-22-13 to 10-28-13]**

- Clustered program using Tina's code. I tested the program with total number of clusters as 5 and 10. Clustering was not proper. Results can be found in the below link.
  
     [Tina's Clustering of programs](https://bitbucket.org/kiruthi/cs297/src/47d1cd55c723f852ed6c87aaeba5c7f477f9b345/Cluster_Tina?at=default)

- Used the downloaded code to calculate the edit distance between all the programs. Edit distance between all programs is given as a table format in the below link.

      [Edit distance results - Downloaded](https://bitbucket.org/kiruthi/cs297/src/47d1cd55c723f852ed6c87aaeba5c7f477f9b345/Cluster_Download?at=default)

- Converted the JSON format so that undefined types are added as name in JSON object instead as a new type. But still facing the same "Core dumped" error.

**Week 11 [10-15-13 to 10-21-13]**

- Found a program online to compute tree edit distance

    [Tree Edit Distance Website](http://www.inf.unibz.it/dis/projects/tree-edit-distance/index.php)

- The input to the above program is of the format {a{b{c}{d}}{e}}
- Wrote a Java program to transform the generated AST into tree of above format.
- Before converting the AST to above tree format, have normalized the AST by replacing all variable names, class names, number constants to a constant value.
- Succesfully calculated th edit distance between two trees using the downloaded jar. Sample output is given in the below link:

    [Tree Edit Distance - Sample Output](https://bitbucket.org/kiruthi/cs297/wiki/Tree%20Edit%20Distance%20-%20Online%20Downloaded)

- Wrote a Java program to convert the generated AST into JSON object as per Jonathan's request.
- Not able to run Jonathan's code with the genrated JSON. Trying to fix the error.I am getting the below error:

```
#!unix


terminate called after throwing an instance of 'std::out_of_range'
  what():  map::at
Aborted (core dumped)
```
  
**Week 10 [10-08-13 to 10-14-13]**

- Wrote a program to cluster programs based on hashing.
- Approach followed: 
* Converted the tree to the below format:

```
#!unix

n0 -> [n1, n2]
n2 -> [n3, n5] etc..
```
* Replaced all constants numbers with 0.
* Replaced all variable names to a constant string.
* Replaced the classname to a constant.
* Replaced all the method variables to a constant name.
* Finally hashed the tree and clustered the programs based on hashes.
- I am able to cluster exactly same programs where they have changed variable name, or added comments, or added extra lines together.

**Week 9 [10-03-13 to 10-07-13]**

- Corrected the error in Tina's code. Now I am able to cluster the program. The problem is the clustering does not happen as expected. We have to specify the number of clusters in the code. In this case if I specify the number of clusters as 5, then the program tries to group the files in 5 clusters. In this case we cannot use this directly to our code as we do not know how many clusters to be expected out of all the files.
- I am able to successfully compile and run Jonathan's code. Learning about c++ programming to completely understand the program.
- Read the papaer specified by Jonathan.
- Elasticsearch is faster compared to Mongo DB or unix file system. But the problem is it takes time to retrive all the results. Link to the sample queries of elasticserach is given below:  

    [Elasticsearch Queries](https://bitbucket.org/kiruthi/cs297/wiki/Elasticsearch)

**Week 8 [09-23-13 to 09-30-13]**

- Successfully compiled and ran Tina's code. Clustering is not working as expected. Each cluster has only one document in it. Also the number of finger prints displayed for each cluster is wrong. My guess is that it displays the same document in all the 10 clusters as the number of finger prints is same for all clusters.
- Created a JSON object out of the generated AST.
- Professor Jonathan have sent me his code.
- I am not able to compile his code. I am facing some issues.
- Had a look at how string distance between two programs can be computed. But I feel that it would not be the right approach to get the similarity between the program.

**Week 7 [09-05-13 to 09-11-13]**

- Installed mongoDB and elasticsearch on cs33.
- Transferred all the data under netbrat folder to MongoDB.
- Created index for all the files inserted in MongoDB.
- Tested the performance of MongoDB combined with elasticsearch against normal unix commands.
- Elasticsearch is faster than searching in MongoDB or with unix commands. But I found an issue with elastic search. Have posted my question in stackoverflow for any help. Please find the link to the question below:

    [Link to stackoverflow question](http://stackoverflow.com/questions/18737687/elasticsearch-not-indexing-all-documents)

- Querying MongoDB is faster than unix commands.
- Performance report of MongoDB, elasticsearch and unix commands can be found in the below wiki link.

     [Performance Report](https://bitbucket.org/kiruthi/cs297/wiki/Elasticsearch,%20MongoDB%20and%20Unix%20search%20queries%20performance%20report)

**Week 6 [08-30-13 to 09-04-13]**

- Downloaded Antlr to generate AST for a JAVA program.
- Problems Faced:
       - Initial Java Grammar I downloaded had some errors in the grammar so I was not able to generate the parser and lexer for the grammar file.
       - Downloaded AntlrWorks - a GUI for Antlr and used it to validate the Java grammar file.
       - Did not know that the grammar file is different for different version of Antlr.
- Able to successfully generate AST for a JAVA program using Antlr.
- Had a meeting with Kevin and discussed on the requirements of new VM.
- Emailed Professor Jonathan at Stanford and he has given some basic idea of how edit distance can be calculated. I have requested him to provide the implementation to get a better understanding of the algorithm. He also mentioned about the paper "Exact and approximate algorithms for unordered tree matching" which describes about the algorithm used. The link to the paper is given below:

[Paper](http://ieeexplore.ieee.org.libaccess.sjlibrary.org/stamp/stamp.jsp?tp=&arnumber=286387)

**Week 5 [08-23-13 to 08-29-13]**

- Installed elastic search.
- Transferred some files to MongoDB for testing elastic search.
- Problems Faced:
       - Version of MongoDB I installed was not compatible with the elastic search version.
       - I transferred the files to MongoDB without specifying the type of the file [like: text/plain] so elastic search was not able to index the files properly so the search was not working.
       - Was specifying the wrong collection name in MongoDB so the indexing was not happening.
       - Had to do some research to find out the way to query files using elastic search.
- Finally, Was able to successfully search for a file or with a word in the file in MongoDB using elastic search.

**Week 4 [06-11-13 to 06-10-13]**

- Installed Mongo DB in local.
- Researched on ways to insert data in the database.


**Week 3 [06-03-13 to 06-10-13]**

- Wrote a java program to traverse through all the directories in a given path to find a file specified.
- Found that the program took 4 hours to iterate through 22,000 directories. After 4 hours the connection to server timed out but the program did not complete.
- Tried to do the same task using an UNIX find command but same thing happened.
- Dr.Horstmann specified that the same program ran in 5 minutes when all the directories are exported to local hard disk.
- But SSH'ing to the server and running the program takes more time.
- So decided to export the data to Mongo DB.

The java program can be found in the below repo link:

https://bitbucket.org/kiruthi/cs297/src/b670b9ed47d18e0f2e29276623ecb8b84ee50c99/GetFileLocation?at=default


**Week 2 [05-27-13 to 06-2-13]**

- Built the checker successfully.
- Was researching some Java code / pearl script to speed up the shell commands in cs12 server. [1 hour]


**Week 1 [05-20-13 to 05-26-13]**

- Have set up SSH key in BitBucket and have cloned the repo to my local machine [1 hour]
- Was looking through some research papers [1 hour] 