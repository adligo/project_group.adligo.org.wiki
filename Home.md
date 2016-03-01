Welcome to the project_group.adligo.org wiki!

This is a temporary site for some quick documentation about the adligo.org software suite which is comprised of;<br/>

**Three Current Systems, with more to come...** <br/>
<b>Addoc</b> (a documentation system focused on creating revenue through adds).<br/>
<b>Fabricate</b> (a concurrent build and development tool).<br/>
<b>Tests4j</b> (a concurrent testing tool, for testing software at three scopes).<br/>
...<br/>
<b>Intelligence4j</b> (a central hub for input of analysis(Use-Cases, Issues), organization of work, and reporting of work accomplished, in short it will be like <a href="https://www.atlassian.com/software/jira/">JIRA</a> with massive improvements). <br/>
<b>Taxi</b> (a message/api routing protocol (piggy backed on http, https, ws, wss)/router which is deployed on Jetty in a public or private cloud; Sanctum's companion system).<br/>
<b>Sanctum</b> (a middleware connection system which connects to Taxi to accept messages/api calls and facilitate connectivity to databases, filesystems, etc; Taxi's companion system). <br/>

**Many Projects**
The adligo.org projects either complement the systems or provide a library of 
functionality to any one who needs it.<br/>

To compile the software from scratch (mostly for other developers);<br/>
1) download and install Git<br/>
    <b>Note the initial release requires the git client 1.9.3, due to a bug
    in checking the version of Git in Fabricate.</b><br/>
2) download and install Java (1.8 is preferred, although 1.7 can work)<br/>
3) download and install Eclipse<br/>
4) Build or get and install Fabricate;<br/>
  ` To get and install Fabricate download it from here; `<br/>
  ` http://adligo.org/repository/org/adligo/fabricate/vg0_1_2/`<br/>
  ` Extract it and make the files in the bin directory executable.`<br/>
  ` (i.e. chmod +x bin/* )` <br/>
  ` Set the following environment variables; `<br/>
  `    JAVA_HOME (where you installed java) `<br/>
  `    FABRICATE_HOME (where you installed/extracted Fabricate)`<br/>
  `    PATH (must contain Git/bin, Fabricate/bin)`<br/>
  `       (Also note on Windows the PATH must contain `<br/>
  `                   Git/cmd for the ssh-agent)`<br/>
  `   To build Fabricate`<br/>
  `   Install Ant;`<br/>
  `   http://ant.apache.org/`<br/>
  `   Get the Fabricate source;`<br/>
  `   git clone git@github.com:adligo/fabricate.adligo.org.git`<br/>
  `   run ant in the fabricate.adligo.org directory, and then follow `<br/>
  `   the above instructions for installing Fabricate`<br/>

 ` By now you should be able to run;`<br/>
 `  fab -v`<br/>
 `  Which will display something like;`<br/>
 ` Version vg0_1_2.`<br/>
 ` Compiled on 4/1/15 8:48:15 AM CDT.`<br/>
5) Obtain all the projects from github.com and build them concurrently;<br/>
  5a) Clone the project_group project and checkout the v0_1 version;<br/>
      `git clone git@github.com:adligo/project_group.adligo.org.git`<br/>
      `cd project_group.adligo.org`<br/>
      `git checkout v0_1`<br/>
      `fab`<br/>
6) Setup a development environment (the first step is important!)<br/>
     `mkdir work`<br/>
     `cd work`<br/>     
     `git clone git@github.com:adligo/project_group.adligo.org.git`<br/>
     `cd project_group.adligo.org`<br/>
     `git checkout v0_1`<br/>
     `fab -d`<br/>
     `fab -d cmd=classpath2eclipse`<br/>
     `From Eclipse import the projects from the work directory `
     `and set the FAB_REPO environment variable.`
     `The new Test4j dependent projects are currently run only through main methods `
     `in the top of the src directories (i.e. tests4j_tests...RunAllTrials)`

Questions and comments on the adligo.org java suite can be discussed using the 
<a href="https://groups.google.com/forum/#!forum/adligoorg" > adligo.org Google Group;</a><br/>

Donations may be made using instructions here;<br/>
http://www.plumfund.com/crowdfunding/adligoorg