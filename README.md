# Fella Fino Barbearia — Site de agendamento

Site de uma página só (`index.html`), sem build. Abre direto no navegador.

## O que tem
- Abertura com letreiro, barra de carregamento e tesoura cortando a tela
- Agendamento em 4 passos: profissional, serviço, dia e horário, confirmação
- Agenda de 30 em 30 minutos (serviços de 60 e 90 min ocupam horários seguidos)
- Pop-up de lembrete (Google Agenda / arquivo .ics) e pop-up para enviar o horário no WhatsApp
- Barra de rolagem em formato de tesoura, efeitos 3D e movimento constante

## Onde editar (no começo do `<script>` do index.html)
- `BARBEIROS`: nomes e fotos dos profissionais
- `SERVICOS`: nome, preço (`null` = "Consultar"), duração em minutos, descrição e foto
- `WHATS_LINK`: link do WhatsApp da barbearia
- `FIREBASE`: `{projectId:"", apiKey:""}`. Vazio = modo demonstração (reservas só no aparelho)

## Ligar o banco (Firebase) — agenda compartilhada
1. Em console.firebase.google.com, crie um projeto e um **Firestore Database** (modo produção, região `southamerica-east1`).
2. Aba **Regras**: cole o conteúdo de `firestore.rules` e publique.
3. Em Configurações do projeto, crie um app **Web** e copie `apiKey` e `projectId`.
4. Cole os dois valores em `FIREBASE` no `index.html`.
5. Em Firestore, crie uma política **TTL** no campo `expireAt` das coleções `ocupados` e `pedidos` (apaga reservas antigas sozinho).
6. No Google Cloud (Credenciais), restrinja a chave de API ao domínio do site (referenciadores HTTP).

Cada reserva usa a data no nome do registro, então todo dia começa com a agenda vazia.
Nome e telefone dos clientes ficam em `pedidos`, que o site não consegue ler (só o painel do Firebase).

## Publicar no GitHub Pages
1. Crie um repositório público no GitHub.
2. Envie os arquivos (comandos abaixo).
3. Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.
4. O site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Comandos Git (na pasta do projeto)
```
git init
git add .
git commit -m "Site Fella Fino Barbearia"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
git push -u origin main
```

## Pendências
- Conferir se existe o serviço "01" (os prints do AppBarber começavam no 02)
- Completar descrições que estavam cortadas nos prints
- Confirmar se há mais profissionais além dos 7
- Fotos reais do leque "Nossos cortes" (`FOTOS_LEQUE`)
