# Just some quickies

Jenkins job that I'm retiring: 
* `cd P5 && rm -f dist-source.stamp dist-schema.stamp dist-test.stamp dist-database.stamp dist-doc.stamp dist-exemplars.stamp`
* `cd P5 && make VCS=git INJENKINS=true XSL=${JENKINS_HOME}/jobs/Stylesheets-dev/lastSuccessful/archive/dist/xml/tei/stylesheet clean validate exemplars test html-web`
* `cd P5 && make VCS=git INJENKINS=true XSL=${JENKINS_HOME}/jobs/Stylesheets-dev/lastSuccessful/archive/dist/xml/tei/stylesheet teiwebsiteguidelines`
* files to archive: `P5/Guidelines-web/**`

Replacing that with some mixture based on:
* `cd P5 && make VCS=git INJENKINS=true XSL=${JENKINS_HOME}/jobs/Stylesheets-dev/lastSuccessful/archive/dist/xml/tei/stylesheet clean dist`
* to archive: `P5/Guidelines-web/**, P5/release/xml/**, P5/release/doc/**`