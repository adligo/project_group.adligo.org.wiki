Welcome to the project_group.adligo.org wiki!

This is a temporary site for some quick documentation about the adligo.org software suite which is comprised of;<br/>

3 Systems<br/>
Addoc (a documentation system focused on creating revenue through adds).<br/>
Fabricate (a concurrent build and development tool).<br/>
Tests4j (a concurrent testing tool, for testing software at three scopes).<br/>

Many Projects
The adligo.org projects either complement the systems or provide a library of 
functionality to any one who needs it.

To compile the software from scratch (mostly for other developers);
1) download and install Git
2) download and install Java (1.8 is preferred, although 1.7 can work)
3) download and install Eclipse
4) Build or get and install Fabricate;
    To get and install Fabricate download it from here; 
    http://adligo.org/repository/org/adligo/fabricate/vg0_1_2/
    Extract it and make the files in the bin directory executable (i.e. chmod +x bin/* ).
    Set the following environment variables;
    JAVA_HOME (where you installed java) 
    FABRICATE_HOME (where you installed/extracted Fabricate)
    PATH (must contain Git/bin, Fabricate/bin)
      (Also note on Windows this must contain Git/cmd)

   To build Fabricate
   Install Ant;
   http://ant.apache.org/
   Get the Fabricate source;
   git clone git@github.com:adligo/fabricate.adligo.org.git
   run ant in the fabricate.adligo.org directory