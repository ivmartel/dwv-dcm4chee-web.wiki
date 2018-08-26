# Welcome to the dwv-dcm4chee-web wiki!

`dwv-dcm4chee-web` is an open source dcm4chee-web3 link provider to preview DICOM series and instances using [dwv](https://github.com/ivmartel/dwv), an open source HTML5/JavaScript DICOM Web Viewer. 

For some original archive, see this [thread](https://groups.google.com/forum/?hl=en&fromgroups=#!topic/dcm4che/I-99m7p4N4I) on the dcm4che Google group and DWV issue [#1](https://github.com/ivmartel/dwv/issues/1). 

## Versions and links

`dwv-dcm4chee-web` works with: 
 * dcm4chee [2.17.1-mysql](http://sourceforge.net/projects/dcm4che/files/dcm4chee/2.17.1/dcm4chee-2.17.1-mysql.zip/download) and [2.18.1-mysql](http://sourceforge.net/projects/dcm4che/files/dcm4chee/2.18.1/dcm4chee-2.18.1-mysql.zip/download) (see the installation [manual](http://www.dcm4che.org/confluence/display/ee2/Installation)). These versions need JBOSS [4.2.3.GA](http://sourceforge.net/projects/jboss/files/JBoss/JBoss-4.2.3.GA/jboss-4.2.3.GA.zip/download) and the Java JDK [1.7](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html) (now in the archives)
 * weasis-pacs-connector [4.0.0](https://sourceforge.net/projects/dcm4che/files/Weasis/weasis-pacs-connector/4.0.0/weasis-pacs-connector.war/download) to [5.0.1](https://sourceforge.net/projects/dcm4che/files/Weasis/weasis-pacs-connector/5.0.1/weasis-pacs-connector.war/download)

`dwv-dcm4chee-web` [v0.3.0](https://github.com/ivmartel/dwv-dcm4chee-web/releases/download/v0.3.0/dwv-dcm4chee-web.jar) works with:
 * dwv viewer `war` such as [dwv-viewer_dwv-jqmobile-0.2.0.war](http://ivmartel.github.io/dwv-dcm4chee-web/distrib/dwv-viewer_dwv-jqmobile-0.2.0.war) (rename to `dwv-viewer.war`)

The legacy `dwv-dcm4chee-web` [v0.2.0](https://github.com/ivmartel/dwv-dcm4chee-web/releases/download/v0.2.0/dwv-dcm4chee-web.jar) works with:
 * dwv `war` version [0.13](http://ivmartel.github.io/dwv-dcm4chee-web/distrib/dwv-0.13.0.war), [0.17](http://ivmartel.github.io/dwv-dcm4chee-web/distrib/dwv-0.17.0.war), [0.19](http://ivmartel.github.io/dwv-dcm4chee-web/distrib/dwv-0.19.2.war), [0.20](http://ivmartel.github.io/dwv-dcm4chee-web/distrib/dwv-0.20.1.war) and [0.22](http://ivmartel.github.io/dwv-dcm4chee-web/distrib/dwv-0.22.1.war) (rename to `dwv.war`)

## Build

In order to build this project, you need: Java jdk and [Maven](http://maven.apache.org/download.cgi). Check out the build steps from the [travis](https://github.com/ivmartel/dwv-dcm4chee-web/blob/master/.travis.yml) file and the build log. The current build is generated using Java 1.7 and Maven 3.2. The result is the `dwv-dcm4chee-web.jar` file.

To create the dwv `war` file, type `jar -cvf dwv-viewer.war *` at the root of the dwv repository. The travis build of this repo automatically creates a war file for a specific version, see the [update-gh-pages.sh#L12](https://github.com/ivmartel/dwv-dcm4chee-web/blob/master/resources/update-gh-pages.sh#L12) script.

The viewer will then be available from the server at: [http://localhost:8080/dwv-viewer](http://localhost:8080/dwv-viewer)

## Example PACS

See the [dcm4chee users](http://www.dcm4che.org/confluence/pages/viewpage.action?pageId=393) for some example and some on-line test PACS:
 * [Cardiacatlas](https://cardiacatlas.org:8443/dcm4chee-web/) (see [data access](http://www.cardiacatlas.org/web/guest/data-access))
 * [dicom.vital-it.ch](http://dicom.vital-it.ch:8089/dcm4chee-web3/) (user/user)

## Notes

Dcm4chee installation details:
  * Under Windows7:
    * Mysql provides a bundle including a server: [MySQL Community Server](http://www.mysql.com/downloads/mysql/)
    * to launch the PACS: start the MySQL56 service and then run the `run.bat` of the `bin` folder, you can then access the web interface at [http://localhost:8080/dcm4chee-web3](http://localhost:8080/dcm4chee-web3).
    * Or you can use the [wampserver](http://www.wampserver.com)

To add data to the dcm4chee database, use (for example) `dcmsnd DCM4CHEE@localhost:11112 data`. The command is part of the [dcm4che2](http://sourceforge.net/projects/dcm4che/files/dcm4che2/) toolkit.