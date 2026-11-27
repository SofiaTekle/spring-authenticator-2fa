# Spring Authenticator 2FA

## Om projektet

Det här projektet är en webbapplikation byggd med Spring Boot som hanterar registrering och inloggning av användare med
möjlighet att aktivera tvåfaktorsautentisering (2FA).

Syftet med applikationen är att göra inloggningen säkrare genom att använda två steg vid autentisering: användarens
lösenord och en engångskod från en authenticator-app.

## Funktioner

- Registrering av användare med e-post och lösenord.
- Möjlighet att aktivera tvåfaktorsautentisering (2FA) vid registrering.
- QR-kod genereras vid aktivering av 2FA och kan scannas med Microsoft Authenticator.
- Inloggning med användarnamn och lösenord.
- Verifiering med en sexsiffrig engångskod vid aktiverad 2FA.
- Skydd av sidor som kräver att användaren är inloggad och har genomfört verifieringen.
- Utloggning.

## Tekniker

- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- Thymeleaf
- BCrypt för lösenordshashning
- TOTP för tvåfaktorsautentisering
- QR-koder
- Bootstrap

