# Nota de Encomenda - App Android

Aplicação Android (WebView) que embute a ferramenta de Notas de Encomenda.

## Como gerar o APK

### Requisitos
- Android Studio (versão recente) instalado no computador
- JDK 17 ou superior

### Passos

1. Abra o **Android Studio**
2. Escolha **Open** e selecione a pasta `NotaEncomendaApp`
3. Aguarde o Gradle sincronizar (pode demorar na primeira vez)
4. Vá a **Build → Build Bundle(s) / APK(s) → Build APK(s)**
5. Quando terminar, clique em **locate** para encontrar o ficheiro `app-debug.apk`
6. Transfira o APK para o telemóvel e instale (pode ser necessário ativar "Fontes desconhecidas")

### Para gerar APK de release (assinado)
1. **Build → Generate Signed Bundle / APK**
2. Siga as instruções para criar uma keystore
3. Escolha APK e compile

## Notas
- A aplicação funciona offline
- Os dados (produtos, logo, etc.) são guardados localmente no telemóvel
- O ícone é azul com um símbolo de documento (pode ser alterado no Android Studio)
- Nome da app: **Nota de Encomenda**
- Package: `com.notaencomenda.app`

## Personalização
- Para mudar o nome: edite `app/src/main/res/values/strings.xml`
- Para mudar o ícone: use **File → New → Image Asset** no Android Studio
