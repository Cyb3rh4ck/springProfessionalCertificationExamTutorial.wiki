### ¿Qué es la inyección de dependencia en Spring?
La **inyección de dependencia (Dependency Injection, DI)** es un patrón de diseño fundamental en el framework **Spring**. Se basa en el principio de que un objeto (clase) no debe crear sus propias dependencias (otros objetos que necesita para funcionar), sino que estas deben ser **proporcionadas por un contenedor externo** (como el contenedor de Spring). Esto permite desacoplar las clases, mejorando la flexibilidad y la capacidad de mantenimiento de tu aplicación.

En pocas palabras:
- La clase no crea las instancias de los objetos que necesita.
- El contenedor de Spring es el encargado de **inyectar** esas dependencias donde sean requeridas.

#### Ejemplo básico
Supongamos que tienes una clase `Car` que necesita un objeto de tipo `Engine` para funcionar.

Sin inyección de dependencia:
```java
public class Car {
    private Engine engine;

    public Car() {
        this.engine = new Engine(); // La clase Car crea su propia dependencia
    }
}
```

Con inyección de dependencia (a través del constructor):
```java
public class Car {
    private Engine engine;

    public Car(Engine engine) {
        this.engine = engine; // El objeto Engine es inyectado desde fuera
    }
}
```

Spring maneja automáticamente esta inyección si configuras los beans de tu aplicación.

---

### Tipos de inyección de dependencias en Spring
Spring ofrece tres maneras principales para realizar la inyección de dependencias:
1. **Inyección por constructor**: Las dependencias se pasan como parámetros del constructor.
2. **Inyección por setter**: Las dependencias se configuran mediante métodos `set`.
3. **Inyección por campo (field)**: Se usa la anotación `@Autowired` directamente sobre un atributo de la clase.

Ejemplo con anotaciones:
```java
@Component
public class Car {
    @Autowired
    private Engine engine; // Spring se encargará de inyectar un bean de tipo Engine
}
```

---

### Ventajas de la inyección de dependencia
1. **Desacoplamiento**: Las clases no dependen de implementaciones específicas de otras clases. En su lugar, dependen de interfaces o abstracciones, lo que facilita los cambios en el código.
   - Ejemplo: Puedes cambiar el motor de un coche de gasolina a eléctrico simplemente cambiando el bean `Engine`.

2. **Facilidad de prueba**: Al inyectar dependencias, es más fácil realizar pruebas unitarias utilizando **mocks** o **stubs**, ya que puedes pasar objetos simulados durante la configuración de la prueba.

3. **Reutilización de código**: Puedes reutilizar las mismas implementaciones de dependencias en diferentes partes de tu aplicación.

4. **Gestión centralizada de objetos**: Spring se encarga de gestionar el ciclo de vida de los objetos (beans), lo que reduce la carga de administración manual del código.

5. **Mayor flexibilidad**: Permite cambiar las implementaciones de una dependencia sin modificar las clases que la utilizan.

---

### ¿Cómo configura Spring las dependencias?
En Spring, puedes configurar las dependencias de dos maneras principales:
1. **Mediante anotaciones (enfoque moderno)**:
   - Usando `@Component`, `@Service`, `@Repository`, y `@Controller` para marcar las clases como beans.
   - Usando `@Autowired` o `@Qualifier` para inyectar dependencias.

2. **Mediante configuración explícita**:
   - En un archivo de configuración Java usando `@Configuration` y métodos con `@Bean`.
   - En un archivo XML (aunque es menos común hoy en día).

Ejemplo de configuración moderna:
```java
@Configuration
public class AppConfig {
    @Bean
    public Engine engine() {
        return new Engine();
    }

    @Bean
    public Car car(Engine engine) {
        return new Car(engine); // Spring inyectará la dependencia Engine en Car
    }
}
```

---

En resumen, la **inyección de dependencia** es una técnica esencial que permite que las clases sean más flexibles, fáciles de probar y menos dependientes entre sí. Spring la implementa de manera automática, simplificando la creación y gestión de dependencias en tus aplicaciones. 