# translating the CQL into ELM
If you are making changes to CQL logic outside of the MAT, you need to translate the CQL into ELM. To do this, you need to run the CQL-to-ELM jar.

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