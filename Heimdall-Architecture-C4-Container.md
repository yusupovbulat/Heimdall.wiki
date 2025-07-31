# C4 Architecture Heimdall (PlantUML)
## C4 Container Scheme
<img width="1399" height="1206" alt="image" src="https://github.com/user-attachments/assets/ad7dbabc-4a5b-4e46-b797-d9b2a552a4c1" />`

### PlantUML Code
```@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml
LAYOUT_LEFT_RIGHT()

' === Users ===
Person(lowvision, "Low Vision User", "ЛНЗ, использует Mobile App")
Person(volunteer, "Volunteer User", "Волонтёр, использует Mobile App")
Person_Ext(community_user, "Community User", "Пользователь внешнего Community API")
Person_Ext(company_user, "Company User", "Пользователь внешнего Company API")

' === External Systems ===
System_Ext(identity, "Identity Provider (Microsoft Entra)", "OAuth/OpenID Connect")
System_Ext(firebase, "Firebase (NoSQL + Push Notifications)", "Хранение чатов и сообщений, пуш-уведомления")

' === Heimdall System ===
System_Boundary(heimdall, "Heimdall System") {
    Container(mobile, "Mobile App (iOS/Android)", "Kotlin/Swift", "Единое приложение для ЛНЗ и волонтёров")
    Container(backend, "Heimdall Backend API", "Node.js / Python / ...", "Серверная часть, обрабатывает все бизнес-операции")
    Container(community, "Community Service", "REST API", "Публичное API для внешнего сообщества")
    Container(company, "Company Service", "REST API", "Публичное API для компаний")
    ContainerDb(sql_db, "Heimdall Database", "SQL DB", "Хранит пользовательские настройки и заявки на помощь")
}

' === Relationships ===
lowvision --> mobile : "Использует"
volunteer --> mobile : "Использует"

mobile --> backend : "REST API\n(авторизация, заявки на помощь)"
mobile --> firebase : "Firebase SDK\n(чаты, пуши)"

backend --> sql_db : "SQL queries"
backend --> identity : "OAuth/OpenID Connect"
backend --> community : "Внутренние вызовы\nREST API"
backend --> company : "Внутренние вызовы\nREST API"

community_user --> community : "REST API"
company_user --> company : "REST API"

' === Legend ===
SHOW_LEGEND()

@enduml
```
