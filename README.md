# Dashboard de treino

Dashboard estático para arquivos `.tcx` exportados do relógio. A página abre vazia; o arquivo é lido só no navegador de quem abre, nada é enviado a servidor nenhum e nenhum dado de treino fica no repositório.

## Publicar no GitHub Pages (conta pessoal)

1. Entre na pasta do projeto:

   ```bash
   cd ~/workspace/treino-dashboard
   ```

2. Crie o repositório local:

   ```bash
   git init -b main
   git add index.html README.md .gitignore
   git commit -m "feat: dashboard de treino"
   ```

   O e-mail do commit fica público. Para não expor o pessoal, use o endereço `noreply` do GitHub (Settings → Emails) com `git config user.email` antes do commit.

3. Crie o repositório no GitHub **com o dono explícito `pitfritsch`**, nunca dentro de uma organização:

   ```bash
   gh repo create pitfritsch/treino-dashboard --public --source . --push
   ```

   Repositório público é necessário para o Pages no plano gratuito. Não tem problema: o repositório só contém o código.

4. Ligue o Pages:

   ```bash
   gh api -X POST repos/pitfritsch/treino-dashboard/pages -f "source[branch]=main" -f "source[path]=/"
   ```

   Ou pela interface: Settings → Pages → Branch `main`, pasta `/ (root)`.

5. Em um ou dois minutos o site fica em `https://pitfritsch.github.io/treino-dashboard/`.

## Cuidados

- Nunca faça commit de arquivos `.tcx` nem de versões do dashboard com dados embutidos: o trajeto GPS mostra de onde você sai e para onde volta.
- O mapa usa os tiles cinza da Esri (sem chave).
