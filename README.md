# CifraChain

Aplicação estática para encriptar e decriptar textos e arquivos com uma cadeia de cifras diretamente no navegador — agora com suporte a **Criptografia Pós-Quântica (PQC — padrões NIST FIPS 203, 204 e 205)**, **Gerenciador de Chaves PQC**, **Simulador Interativo de Criptografia Quântica (QKD — Protocolo BB84)** e **Tour Guiado Interativo**.

Os dados são processados 100% no próprio dispositivo; não há servidor de aplicação nem etapa de build obrigatória.

## Publicar no GitHub Pages

1. Coloque `index.html`, `favicon.svg`, `.nojekyll` e `README.md` na **raiz da branch `main`**.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/(root)`, e salve.
5. Abra o endereço exibido nessa mesma tela após a publicação.

## Executar localmente

Basta abrir `index.html` em um navegador moderno ou iniciar um servidor local:

```bash
python -m http.server 8000
```

Depois abra `http://localhost:8000`.

## Recursos

- **Cadeias de cifras reordenáveis e configuráveis** (Encriptar e Decriptar em ordem inversa).
- **Criptografia Pós-Quântica (NIST PQC — agosto de 2024):**
  - **ML-KEM-768 + AES-256-GCM (NIST FIPS 203):** Encapsulamento de chave pós-quântico (`mlkem` via ES Module) combinado com cifra autenticada AES-256-GCM e HKDF-SHA256.
  - **Modo Híbrido (X25519 / ECDH P-256 + ML-KEM-768 + AES-256-GCM):** Defesa dupla contra ataques clássicos e quânticos (*Harvest Now, Decrypt Later*).
  - **Assinatura Digital Pós-Quântica (NIST FIPS 204 ML-DSA-65 & FIPS 205 SLH-DSA-SHA2-128s):** Geração de chaves, assinatura e verificação de autenticidade e integridade via `@noble/post-quantum`.
- **Cifras clássicas e utilitários:** AES-GCM 256, AES-CBC 256, Base64, Hex, URL encode, XOR, RC4, César, Vigenère, Atbash, Morse, Bacon e GZIP.
- **Simulador Quântico (QKD — Protocolo BB84):** Aba dedicada e explicativa demonstrando polarização de fótons, bases retilínea/diagonal, interceptação por espião ("Eve"), cálculo de QBER e reconciliação de chave.
- **Tour Guiado Interativo:** Modal de boas-vindas e guia visual passo a passo apontando para cada função da interface.
- **Perfis e Pacotes de Descriptografia:** Exportação/importação JSON com proteção por senha mestre (AES-GCM/PBKDF2) e histórico local no navegador.

**Nota de segurança:** Para proteção real contra ameaças atuais e futuras, utilize **Híbrido (ECDH + ML-KEM-768 + AES-GCM)** ou **ML-KEM-768 + AES-GCM** (com assinatura **ML-DSA-65** ou **SLH-DSA** para autenticidade). XOR, RC4, César, Vigenère, Atbash, Morse e Bacon são cifras didáticas.
