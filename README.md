# The Aulab Chronicle

**The Aulab Chronicle** è una piattaforma editoriale full-stack sviluppata in **Java 25** e **Spring Boot** come progetto finale di specializzazione. L'applicazione gestisce l'intero flusso redazionale di un giornale online, integrando autenticazione basata sui ruoli, cloud storage per le immagini e notifiche email.

---

## Funzionalità Principali

* **Autenticazione e Sicurezza:** Registrazione, login e controllo degli accessi gestiti tramite **Spring Security** e **Thymeleaf Extras**, con autorizzazioni differenziate per i vari ruoli redazionali (**Admin**, **Revisor**, **Writer**).
* **Gestione Articoli (CRUD) e Cloud Storage:** Creazione, modifica, approvazione e cancellazione degli articoli. Le immagini di copertina vengono caricate e gestite su bucket cloud tramite integrazione con **Supabase Storage**.
* **Architettura a Livelli e Validazione:** Separazione delle responsabilità con pattern MVC, utilizzo di DTO mappati tramite **ModelMapper**, riduzione del boilerplate con **Lombok** e validazione dei form lato server con **Jakarta Validation**.
* **Sistema di Notifiche Email:** Invio automatico di comunicazioni e notifiche di servizio tramite **Spring Boot Mail** (testato in ambiente sandbox con Mailtrap).
* **Persistenza Relazionale:** Gestione dei dati su database **MySQL** tramite **Spring Data JPA / Hibernate**, accompagnata da script dedicati nella cartella `/sql` per l'inizializzazione dello schema.

---

## Stack Tecnologico

* **Linguaggio:** Java (JDK 25)
* **Framework Backend:** Spring Boot 4.1, Spring Web MVC, Spring Security, Spring Data JPA, Spring Validation, Spring Mail
* **Frontend:** Thymeleaf, HTML5, CSS3, Bootstrap
* **Database & Cloud:** MySQL, Supabase Storage (gestione immagini)
* **Librerie & Tools:** Maven, Lombok, ModelMapper

---

## Installazione Locale

Assicurati di avere installato **JDK 25**, **MySQL** e un account **Supabase** (per il bucket immagini).

1. **Clona il repository:**
   ```bash
   git clone https://github.com/Repain98/the-aulab-chronicle
   cd the-aulab-chronicle
   ```

2. **Prepara il database MySQL:**
   * Crea un database vuoto chiamato `the_aulab_chronicle`.
   * Importa gli script SQL presenti nella cartella `/sql` se necessario.

3. **Configura `application.properties`:**
   Apri `src/main/resources/application.properties` e inserisci le tue configurazioni locali:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/the_aulab_chronicle?serverTimezone=UTC&useSSL=false
   spring.datasource.username=TUO_UTENTE_MYSQL
   spring.datasource.password=TUA_PASSWORD_MYSQL

   supabase.url=TUO_URL_SUPABASE
   supabase.key=TUA_CHIAVE_SUPABASE
   supabase.bucket=/storage/v1/object/NOME_BUCKET/
   supabase.image=/storage/v1/object/public/NOME_BUCKET/

   spring.mail.host=sandbox.smtp.mailtrap.io
   spring.mail.port=2525
   spring.mail.username=TUO_USERNAME_MAILTRAP
   spring.mail.password=TUA_PASSWORD_MAILTRAP
   ```

4. **Avvia l'applicazione tramite Maven Wrapper:**
   ```bash
   ./mvnw spring-boot:run
   ```
   *(Su Windows utilizza `mvnw.cmd spring-boot:run`)*

5. **Accedi al portale:**
   Apri il browser e visita `http://localhost:8080`.
