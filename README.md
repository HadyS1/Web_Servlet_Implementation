Servlet Hady Souaiby

A simple Java web application demonstrating basic Servlet functionality using Apache Tomcat.

Project Structure:
```
Servlet_Hady_Souaiby/
├── src/
│   ├── com/example/
│   │   └── HelloServlet.java    # Main servlet handling GET requests
│   └── Main.java                # Default IDE template 
├── war_build/                   # Web application build output
│   ├── index.html               # Home page
│   └── WEB-INF/
│       ├── web.xml              # Servlet configuration
│       └── classes/             # Compiled Java classes
├── MyApp.war                    # Deployable WAR archive
└── README.md
```


1-Features
-Home Page (`index.html`): A simple landing page with a link to the Hello Servlet
-Hello Servlet (`/hello`): Responds to GET requests and displays "Hello Hady Souaiby"

2-Requirements
-Java 8 or higher
-Apache Tomcat 9.x (configured in the project using `servlet-api.jar`)
-IntelliJ IDEA

3-Building and Deployment

Build from source:
1. Compiled `HelloServlet.java` and place the `.class` file in `war_build/WEB-INF/classes/com/example/` (by copying from cmd)
2. Made sure the `war_build/` structure matches the correct layout
3. Compressed the `war_build/` contents into a WAR file:
   ```bash
   jar -cvf MyApp.war -C war_build .
   ```
4. Pasted the WAR to Tomcat's `webapps/` directory

4-Running the Application
1. Started Apache Tomcat
2. Opened a browser and navigate to:
   -Home page: `http://localhost:8080/MyApp/`
   -Hello Servlet: `http://localhost:8080/MyApp/hello`

Note: My port is `8080` and my context path is `MyApp`.

5-Servlet Configuration

The servlet is configured in `WEB-INF/web.xml`:

-Servlet name: HelloServlet
-Class: `com.example.HelloServlet`
-URL pattern: `/hello`

Everything is explained in details and in order of steps in the pdf file with screenshots.
SOUAIBY Hady (232105)
