## Welcome to the dwv-dcm4chee-web wiki!

This page is a _rough_ list of notes taken during the creation of this connector... For some original archive, see this [thread](https://groups.google.com/forum/?hl=en&fromgroups=#!topic/dcm4che/I-99m7p4N4I) on the dcm4che Google group and DWV issue [#1](https://github.com/ivmartel/dwv/issues/1). 

***

v0.2.0 works with: 
 * dcm4chee [2.17.1-mysql](http://sourceforge.net/projects/dcm4che/files/dcm4chee/2.17.1/dcm4chee-2.17.1-mysql.zip/download) and [2.18.1-mysql](http://sourceforge.net/projects/dcm4che/files/dcm4chee/2.18.1/dcm4chee-2.18.1-mysql.zip/download) (see the installation [manual](http://www.dcm4che.org/confluence/display/ee2/Installation))
 * JBOSS [4.2.3.GA](http://sourceforge.net/projects/jboss/files/JBoss/JBoss-4.2.3.GA/jboss-4.2.3.GA.zip/download)
 * JDK 1.7
 * [weasis-pacs-connector](https://github.com/nroduit/weasis-pacs-connector) [4.0.0](https://sourceforge.net/projects/dcm4che/files/Weasis/weasis-pacs-connector/4.0.0/weasis-pacs-connector.war/download)

***

Add DWV to dcm4chee-web: put a `dwv.war` in the dcm4chee deploy folder `server\default\deploy`. To create the war file from the sources type `jar -cvf dwv.war *` at the root of the dwv repository. 

You can then access then it from 
 * [http://localhost:8080/dwv/viewers/mobile](http://localhost:8080/dwv/viewers/mobile)
 * [http://localhost:8080/dwv/viewers/static](http://localhost:8080/dwv/viewers/static)
 * [http://localhost:8080/dwv/viewers/simple](http://localhost:8080/dwv/viewers/simple)

***

See the [dcm4chee users](http://www.dcm4che.org/confluence/pages/viewpage.action?pageId=393) for some example and some on-line test PACS:
 * [Cardiacatlas](https://cardiacatlas.org:8443/dcm4chee-web/) (see [data access](http://www.cardiacatlas.org/web/guest/data-access))
 * [dicom.vital-it.ch](http://dicom.vital-it.ch:8089/dcm4chee-web3/) (user/user)

***

Dcm4chee installation details:
  * Under Windows7:
    * Mysql provides a bundle including a server: [MySQL Community Server](http://www.mysql.com/downloads/mysql/)
    * to launch the PACS: start the MySQL56 service and then run the `run.bat` of the `bin` folder, you can then access the web interface at [http://localhost:8080/dcm4chee-web3](http://localhost:8080/dcm4chee-web3).

***

To add data to the dcm4chee database, use (for example) `dcmsnd DCM4CHEE@localhost:11112 data`. The command is part of the [dcm4che2](http://sourceforge.net/projects/dcm4che/files/dcm4che2/) toolkit.