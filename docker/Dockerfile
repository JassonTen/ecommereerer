FROM eclipse-temurin:17-jdk-jammy

# configurar de la aplicacion
ENV APP_HOME=/ecommerceapp
RUN mkdir -p $APP_HOME
WORKDIR $APP_HOME

#Puerto a exponer
EXPOSE 8084

#Copiar el JAR (nombre fijo de la version)
COPY target/ecommerce-*.jar app.jar

#Usuario no root para seguridad
RUN useradd -m appuser && chown -R appuser:appuser $APP_HOME
USER appuser

#Salud del sistema interno
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8084/actuator/health || exit 1


#comando de ejecucion
ENTRYPOINT [ "java", "-jar", "app.jar" ]