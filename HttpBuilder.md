Gradle配置
```groovy
compile 'org.codehaus.groovy:http-builder:0.4.0'
```

Groovy Script
```groovy
import groovyx.net.http.HTTPBuilder
import static groovyx.net.http.Method.GET
import static groovyx.net.http.ContentType.TEXT

def http = new HTTPBuilder('http://www.baidu.com')

http.request(GET,TEXT) { req ->
    url.host = 'www.baidu.com' // overrides default URL
    headers.'User-Agent' = 'Mozilla/5.0'

    response.success = { resp, reader ->
        println 'my response handler!'
        assert resp.statusLine.statusCode == 200
        println resp.statusLine
        System.out << reader // print response stream
    }

    response.'404' = { resp ->  // fired only for a 401 (access denied) status code
        println 'Not found'
    }
}
```

```groovy
import groovyx.net.http.*;
import static groovyx.net.http.ContentType.TEXT

def http = new HTTPBuilder( 'https://search.jd.com' )

http.get( path : '/Search',
        contentType : TEXT,
        query : [keyword:'Groovy'] ) { resp, reader ->

    println "response status: ${resp.statusLine}"
    println 'Response data: -----'
    System.out << reader
    println '\n--------------------'
}
```