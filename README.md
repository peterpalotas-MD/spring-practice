# These are all the things I am learning about spring!


# Setup
Based on content from https://docs.gradle.org/current/samples/sample_building_spring_boot_web_applications.html

to add spring to a `gradle` project update the top of `build.gradle` with

```java

plugins {
    id 'org.springframework.boot' version '3.4.3'
    id 'io.spring.dependency-management' version '1.1.7'
    id 'java'
}

}
```


The plugins block only sets up the "tools" (like the build tasks). The dependencies block is what actually adds the code for RestController and GetMapping to the project.

Add the `implementation 'org.springframework.boot:spring-boot-starter-web'` line to your dependencies block.
This acts as a "meta-dependency" that pulls in a bundle of libraries required to build a web application.


```

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    testImplementation platform('org.junit:junit-bom:5.10.0')
    testImplementation 'org.junit.jupiter:junit-jupiter'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```
## Run Spring boot to test

Can run the springboot project using:

`./gradlew bootRun`


if an error is encountered, the java version may be too high. in which case we should add the following to our `build.gradle`:
```
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}
```

# Basic spring web app

Based on content from: https://spring.io/guides/gs/spring-boot


Spring cannot exist inside the root. so make a package to store it in.
I have created a package here called app

### in here you want to creatse an application

```java
package app;

import java.util.Arrays;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @Bean
    public CommandLineRunner commandLineRunner(ApplicationContext ctx) {
        return args -> {

            System.out.println("Let's inspect the beans provided by Spring Boot:");

            String[] beanNames = ctx.getBeanDefinitionNames();
            Arrays.sort(beanNames);
            for (String beanName : beanNames) {
                System.out.println(beanName);
            }

        };
    }

}
```

`@SpringBootApplication` is a convenience annotation that adds all of the following:

`@Configuration`: Tags the class as a source of bean definitions for the application context.

`@EnableAutoConfiguration`: Tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings. For example, if spring-webmvc is on the classpath, this annotation flags the application as a web application and activates key behaviors, such as setting up a DispatcherServlet.

`@ComponentScan`: Tells Spring to look for other components, configurations, and services in the com/example package, letting it find the controllers.

The `main()` method uses Spring Boot’s `SpringApplication.run()` method to launch an application. Did you notice that there was not a single line of XML? There is no web.xml file, either. This web application is 100% pure Java and you did not have to deal with configuring any plumbing or infrastructure.

There is also a `CommandLineRunner` method marked as a `@Bean`, and this runs on startup. It retrieves all the beans that were created by your application or that were automatically added by Spring Boot. It sorts them and prints them out.


*A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container*
### Also create a basic controller:

```java
package app;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/")
    public String index() {
        return "Greetings from Spring Boot!";
    }

}
```

The class is flagged as a `@RestController`, meaning it is ready for use by Spring MVC to handle web requests. `@GetMapping` maps `/` to the `index()` method. When invoked from a browser or by using curl on the command line, the method returns pure text. That is because `@RestController` combines @Controller and `@ResponseBody`, two annotations that results in web requests returning data rather than a view.

### Unit tests

You will want to add a test for the endpoint you added. Spring Boot provides a test starter for all technologies that it supports.

If you use Gradle, add the following dependency to your build.gradle(.kts) file:

```
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'

}
```

Now write a simple unit test that mocks the servlet request and response through your endpoint, as the following listing shows:

```java
package app;

import static org.hamcrest.Matchers.equalTo;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

@SpringBootTest
@AutoConfigureMockMvc
public class HelloControllerTest {

    @Autowired
    private MockMvc mvc;

    @Test
    public void getHello() throws Exception {
        mvc.perform(get("/").accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(content().string(equalTo("Greetings from Spring Boot!")));
    }
}
```
`MockMvc` comes from Spring Test and lets you, through a set of convenient builder classes, send HTTP requests into the DispatcherServlet and make assertions about the result. Note the use of `@AutoConfigureMockMvc` and `@SpringBootTest` to inject a `MockMvc` instance. Having used `@SpringBootTest`, we are asking for the whole application context to be created. In either case, Spring Boot automatically tries to locate the main application class of your application, but you can override it or narrow it down if you want to build something different.

As well as mocking the HTTP request cycle, you can also use Spring Boot to write a simple full-stack integration test. For example, instead of (or as well as) the mock test shown earlier, we could create the following test:
```java
public class HelloControllerIntegrationTest {

@Autowired
private RestTestClient client;

@Test
public void getHello() {
client.get().uri("/").exchangeSuccessfully()
.expectBody(String.class)
.isEqualTo("Greetings from Spring Boot!");
}
}
```

## Grouping endpoints

```java
@RestController
@RequestMapping("/hello")
public class HelloController {

    @GetMapping
    public String index() {
        return "Greetings from Spring Boot!";
    }

    @GetMapping("/about")
    public String about() {
        return "About this app";
    }
}
```

This gives:

* /hello
* /hello/about


# Serving real HTML pages

This program doesn't yet serve real HTML pages,


In Spring Boot, how a request is handled depends on the controller type.

- `@RestController` is used for REST endpoints.  
  It returns data directly in the HTTP response (such as plain text or JSON). Spring does **not** look for an HTML file.

- `@Controller` is used for real web pages.  
  It returns a **view name**, which Spring resolves to an HTML template (for example `about.html`).

In short:  
`@RestController` → returns data  
`@Controller` → returns HTML pages

```java

@Controller
public class PageController {

    @GetMapping("/about")
    public String about() {
        return "about";
    }
}

```

