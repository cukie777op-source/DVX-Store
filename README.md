# DVX-Store

Loja digital construída com HTML5, CSS3 e JavaScript puro, conectada ao Supabase.

## Arquivos
- `index.html`: estrutura da aplicação.
- `styles.css`: identidade visual responsiva.
- `app.js`: autenticação, catálogo, favoritos, painel administrativo e Storage.
- `assets/icon.svg`: ícone do site.

## Publicar
Não precisa de Node.js, npm, React, Vite ou etapa de build. Para hospedagem estática, use a pasta raiz como diretório de publicação e deixe o comando de build vazio.

## Supabase
O cliente usa a URL do projeto e a chave publishable no navegador. A segurança depende das políticas RLS. Nunca coloque uma chave `service_role` ou `secret` no frontend.

Buckets esperados: `product-images` (5 MB) e `product-files` (50 MB).
Tabelas esperadas: `profiles`, `categories`, `products`, `favorites` e `download_history`.

O primeiro administrador deve ser definido no painel do Supabase, nunca pelo formulário público. Se a confirmação de e-mail estiver ativa, novos usuários precisarão confirmar o endereço antes de entrar.