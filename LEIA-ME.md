# Me deve até a alma 😈 (app de celular + PC)

Siga na ordem. Leva uns 20 minutos.

## 1. Criar o projeto no Firebase (grátis)
1. Entre em https://console.firebase.google.com com sua conta Google.
2. "Criar um projeto" → dê um nome → pode desativar o Google Analytics → Criar.
3. Menu "Build" → **Firestore Database** → Criar banco de dados → modo de **produção** → região `southamerica-east1` (São Paulo) → Ativar.
4. Menu "Build" → **Authentication** → Começar → **E-mail/senha** → Ativar → Salvar.
5. Na tela inicial do projeto, clique no ícone **</>** (Web) → dê um apelido → "Registrar app".
6. Vai aparecer um bloco `const firebaseConfig = { ... }`. Copie o que está entre as chaves.
7. Abra o arquivo `www/firebase-config.js` e troque os valores pelos seus (mantenha o formato `var FIREBASE_CONFIG = { ... };`).

## 2. Travar o banco para só você
Firestore Database → aba **Regras** → apague tudo e cole isto (troque pelo SEU email, em letras minúsculas) → Publicar:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /pessoas/{id} {
      allow read, write: if request.auth != null
        && request.auth.token.email == "SEU_EMAIL@gmail.com";
    }
  }
}
```

## 3. Subir no GitHub (grátis)
1. Crie conta em https://github.com.
2. "New repository" → nome qualquer → **Public** → Create.
3. "uploading an existing file" → arraste TODO o conteúdo desta pasta (incluindo a pasta `.github` e a `www`) → Commit changes.
4. Aba **Actions**: o "Gerar APK" roda sozinho (uns 5 a 10 minutos). Quando ficar verde, clique nele e baixe **app-apk** no final da página. Dentro do zip está o `app-debug.apk`.

## 4. Instalar no celular
Passe o `app-debug.apk` para o celular e abra. O Android vai pedir para permitir instalar de fontes desconhecidas: aceite.

## 5. Usar no PC
1. No repositório: Settings → **Pages** → Source: **GitHub Actions**. Depois, na aba Actions, rode "Site para o PC" (ou faça qualquer mudança) e espere ficar verde.
2. O endereço será `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
3. No Firebase: Authentication → Settings → **Domínios autorizados** → Adicionar `SEU-USUARIO.github.io`.

## 6. Primeiro acesso
No app ou no site: digite o mesmo email das regras, uma senha e toque em **Criar conta**. Nos outros aparelhos, use **Entrar** com o mesmo email e senha. Daí é só usar: o que você lançar em um aparece no outro.

Obs.: a lista que estava na página do Claude não vem junto, é um banco separado. Cadastre de novo as pessoas.
