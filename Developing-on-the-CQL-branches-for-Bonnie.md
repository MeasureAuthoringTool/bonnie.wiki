# relevant repositories
* [projecttacoma/bonnie](https://github.com/projecttacoma/bonnie)
* [projecttacoma/bonnie-bundler](https://github.com/projecttacoma/bonnie_bundler)
* [projecttacoma/cql_qdm_patient_api](https://github.com/projecttacoma/cql_qdm_patientapi)
* [projectcypress/health-data-standards](https://github.com/projectcypress/health-data-standards)

# branches
All branches for CQL work should be based off of the `cql4bonnie` branch of the repository. This is considered the "master" branch for CQL related work.

# pull requests
Just like in the regular master branch, two reviewers should approve pull requests into cql4bonnie branches.

# running bonnie locally with CQL
In order to run bonnie locally for CQL development, the CQL-to-ELM translator jar needs to be running locally. The correct jar is located here. In order to run the jar, you will need the java JDK.

To run the jar, do the following in the command line:
```
java -jar <jar path>
```

## testing the jar
The jar has RESTful end points. A good way to test the jar is to use [postman](https://www.getpostman.com/), which makes creating RESTful requests easy. Your request should look like the following:

```
POST /cql/translator HTTP/1.1
Host: localhost:8080
Content-Type: application/cql
Accept: application/elm+json
Cache-Control: no-cache

<cql content>
```

In postman, this looks like:

Setting the headers:

<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/postman_cql_headers.png" alt="Setting the headers in postman for a CQL request" width="800">


Setting the body:

<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/postman_cql_body.png" alt="Setting the body in postman for a CQL request" width="800">