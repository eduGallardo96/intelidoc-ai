# CLAUDE.md - Guía de contexto para Agentes de IA (Intelidoc AI Backend)

## Stack Tecnológico
- **Lenguaje:** Java 25 (uso intensivo de `Records`, `Text Blocks` para prompts y `Switch Expressions`).
- **Framework:** Spring Boot 4 / Spring Framework 7.
- **IA:** Spring AI (`ChatClient`) conectado a modelos locales mediante Ollama (Llama 3).
- **Mensajería:** Apache Kafka (arquitectura orientada a eventos).
- **Testing:** JUnit 5, Mockito y Testcontainers.

## Comandos de Build y Test
- Compilar proyecto: `mvn clean compile`
- Ejecutar todos los tests: `mvn test`
- Empaquetar sin tests: `mvn clean package -DskipTests`

## Convenciones de Código
- **Inyección de dependencias:** Siempre mediante constructor con campos `private final` (evitar `@Autowired` en atributos).
- **Modelos y DTOs:** Usar siempre `Java Records` inmutables para peticiones, respuestas y mapeo estructurado desde `ChatClient`.
- **Prompts:** Usar `Text Blocks` (`"""`) bien estructurados y validar siempre la salida JSON del LLM antes de procesarla.
- **Manejo de errores:** No capturar `Exception` genérica silenciosamente; usar excepciones de dominio y `@RestControllerAdvice`.

## Reglas y Límites (Qué NO hacer)
- No modificar archivos de configuración de producción ni `docker-compose.yml` sin confirmación explícita.
- No hardcodear URLs, credenciales ni nombres de modelos fuera de `application.yml`.
- Todo nuevo servicio o consumidor de Kafka debe incluir tests unitarios (JUnit 5 + Mockito) cubriendo casos límite antes de hacer commit.
