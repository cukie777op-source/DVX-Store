# DVX-Store | Plano de testes e checklist de lançamento

Este documento separa verificações estáticas de testes que precisam ser executados no navegador e no projeto Supabase real.

## Verificações estáticas realizadas nesta rodada
- [x] HTML carrega styles.css, Supabase JS v2 e app.js.
- [x] Os seletores diretos por ID usados no JavaScript existem no HTML.
- [x] A inicialização verifica se o SDK do Supabase foi carregado.
- [x] O tema não quebra se o navegador bloquear o localStorage.
- [x] A criação de produto valida slug vazio.
- [x] O identificador de categoria é preservado como string (compatível com UUID).
- [x] O layout contém regras mobile e respeita redução de movimento.
- [x] Links de download abrem em nova aba com noopener noreferrer.

## Testes manuais obrigatórios
1. Abrir o site em janela anônima e confirmar que o catálogo carrega.
2. Criar uma conta de teste; confirmar o comportamento de verificação de e-mail.
3. Entrar, sair e entrar novamente.
4. Favoritar um item, atualizar a página e confirmar persistência.
5. Testar busca, categorias e ordenação.
6. Entrar com a conta administradora e confirmar acesso ao painel.
7. Criar um produto sem imagem, depois com imagem e arquivo.
8. Testar rejeição de imagem acima de 5 MB e arquivo acima de 50 MB.
9. Publicar e despublicar um item e confirmar a visibilidade pública.
10. Editar e excluir um item de teste.
11. Testar larguras de 360 px, 768 px, 1024 px e desktop.
12. Conferir Console e Network por erros 4xx/5xx e falhas de CORS/RLS.

## Limitações conhecidas que precisam ser resolvidas antes de produção
- A edição atual usa caixas prompt do navegador e merece um formulário próprio.
- O registro de downloads depende da existência da tabela download_history e das políticas RLS correspondentes.
- O contador de downloads não deve ser tratado como métrica confiável até existir uma política/rotina de servidor contra abuso.
- O navegador não pode decidir quem é administrador. O painel é apenas interface; todas as permissões reais devem estar nas políticas RLS do Supabase.
- Arquivos em buckets públicos podem ser acessados por qualquer pessoa que tenha o URL.
- Upload de arquivos executáveis exige moderação, verificação de origem e avisos claros ao usuário.
- Os testes acima ainda precisam ser executados no navegador conectado ao projeto Supabase.