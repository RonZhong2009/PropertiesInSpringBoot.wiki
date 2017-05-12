https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html  

http://www.fortisfio.com/yaml-file-mapping-values-to-object-list-with-spring-boot/  
YAML file : mapping values to Object list with Spring Boot

https://dzone.com/articles/read-yaml-in-java-with-jackson  
Read YAML in Java with Jackson


http://www.programcreek.com/java-api-examples/index.php?source_dir=KitchenSink-master/Java/Spring/boot/spring-boot-demo-yaml/src/main/java/szaq/spring/boot/ApplicationConfig.java  
How to use YamlPropertySourceLoader, to make the @value enable in SpringBoot.``

```
package szaq.spring.boot;
 
import java.io.IOException; 
 
import org.springframework.boot.autoconfigure.EnableAutoConfiguration; 
import org.springframework.boot.context.properties.EnableConfigurationProperties; 
import org.springframework.boot.env.YamlPropertySourceLoader; 
import org.springframework.context.annotation.Bean; 
import org.springframework.context.annotation.ComponentScan; 
import org.springframework.context.annotation.Configuration; 
import org.springframework.core.env.PropertySource; 
import org.springframework.core.io.ClassPathResource; 
 
/**
 *  
 * Spring Boot AutoConfiguration attempts to automatically configure your Spring application based on the dependencies that it declares 
 *  
 * @author malczyk.pawel@gmail.com 
 * 
 */ 
@Configuration 
@EnableAutoConfiguration 
@ComponentScan 
@EnableConfigurationProperties(ApplicationSetup.class) 
public class ApplicationConfig { 
 
 @Bean 
 public PropertySource<?> yamlPropertySourceLoader() throws IOException { 
  YamlPropertySourceLoader loader = new YamlPropertySourceLoader(); 
  PropertySource<?> applicationYamlPropertySource = loader.load( 
    "application.yml", new ClassPathResource("application.yml"),"default"); 
  return applicationYamlPropertySource; 
 } 
}

```
