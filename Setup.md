OpenAPI plugin for Javalin with Swagger UI:

```java
Javalin.create(config -> {
    String deprecatedDocsPath = "/swagger-docs";
    
    OpenApiConfiguration openApiConfiguration = new OpenApiConfiguration();
    openApiConfiguration.getInfo().setTitle("AwesomeApp");
    openApiConfiguration.setDocumentationPath(deprecatedDocsPath); // by default it's /openapi
    config.plugins.register(new OpenApiPlugin(openApiConfiguration));
    
    SwaggerConfiguration swaggerConfiguration = new SwaggerConfiguration();
    swaggerConfiguration.setUiPath("/swagger"); // by default it's /swagger
    swaggerConfiguration.setDocumentationPath(deprecatedDocsPath);
    config.plugins.register(new SwaggerPlugin(swaggerConfiguration));
    
    ReDocConfiguration reDocConfiguration = new ReDocConfiguration();
    reDocConfiguration.setUiPath("/redoc"); // by default it's /redoc
    reDocConfiguration.setDocumentationPath(deprecatedDocsPath);
    config.plugins.register(new ReDocPlugin(reDocConfiguration));
})
.start(8080);
```