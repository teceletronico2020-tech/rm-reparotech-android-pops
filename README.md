# RM_Reparotech — POPs de Build Android (Capacitor)

Documentação técnica padronizada para transformar aplicações web (HTML/CSS/JS) em APKs Android assinados usando **Capacitor**, **Java 21** e **Gradle** em ambiente Linux (Zorin OS / Ubuntu).

## Estrutura de referência
Todos os procedimentos utilizam o projeto modelo `~/exemplo_pop_app/www/index.html`. Para aplicar em um novo aplicativo, basta substituir `exemplo_pop_app` pelo nome do projeto.

## Índice de Procedimentos
- **POP-TI-001:** Validação e conversão de imagem (JPEG disfarçado → PNG real) via Python/GdkPixbuf.
- **POP-TI-002:** Inicialização do Capacitor, criação da pasta `android/` e distribuição dos ícones `mipmap-*`.
- **POP-TI-003:** Geração ou reutilização da chave de assinatura (`keystore`).
- **POP-TI-004:** Configuração do `build.gradle` (assinatura `release` e `proguard-android-optimize.txt`).
- **POP-TI-005:** Sincronização (`npx cap sync`), compilação `assembleRelease` com limites de memória e cópia do APK para `~/Downloads/`.

## Arquivo completo
- [Baixar / visualizar o PDF completo](./pop_rm_reparotech_android.pdf)

## Notas de segurança
Nenhuma senha real de `keystore` ou dado sensível é armazenado neste repositório. Os exemplos utilizam placeholders (`SUA_SENHA`).
