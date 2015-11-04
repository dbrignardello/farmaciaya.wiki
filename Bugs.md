## Análisis estático

# FindBugs
| Bug | Estado | Justificación |
| ----- | ----- | ----- |
| Field only ever set to null: MailUtilities.bcc, MailUtilities.cc     | Ignorable | La clase de utilidades de e-mail es una clase importada como componente autocontenido. Además, la nulidad del campo es considerada en el código. |
| Use of non-localized String.toUpperCase() or String.toLowerCase() in FarmaciaBean.buscar(), ListadoFarmaciaBean.buscar(), ListadoFarmaciaBean.productoEnFarmacia(String, Farmacia), MailUtilities.config(String[]) | Ignorable | La internacionalización quedó por fuera de alcance de este proyecto. |
| Unused field: MailUtilities.getMailSession | Ignorable | La clase de utilidades de e-mail es una clase importada como componente autocontenido. Además, el bug es de baja prioridad. |
| Unread public/protected field: UsuarioBeanTest.rule | Inválido | Esta declaración es necesaria para el testing unitario complejo con PowerMock. |
| ListadoFarmaciaBean.loadBean() might ignore java.lang.Exception | Válido | Corrección pendiente.  |
| Exception is caught when Exception is not thrown in GeolocationUtilities.pedidoGeolocacion(String), SecurityUtilities.hash(String), ListadoFarmaciaBean.loadBean(), UsuarioBean.login(), UsuarioBean.userRegistration(), UsuarioBean.userRegistration(), ValidacionBean.validar(ComponentSystemEvent) | Válido | Corrección pendiente. |


# PMD
Blocker y Critical violations resueltas.

# Bugs abiertos
En general, en el proyecto hay un mal manejo de los bloques catch de Excepciones. Esto es un bug importante ya que puede enmascarar errores en el código.