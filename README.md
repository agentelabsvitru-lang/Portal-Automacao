# Portal da Automação

Portal pessoal da equipe de Automação de Processos (Vitru): links rápidos, atividades planejadas (diárias, semanais e mensais) com cronômetro, calendário de compromissos, indicadores e relatórios.

Aplicação estática em um único arquivo (`index.html`), sem servidor e sem dependências de build.

## Funcionalidades

| Módulo | O que faz |
|---|---|
| Links | Cartões de acesso rápido, com cor, ícone, busca e reordenação por arrastar |
| Hoje | Atividades do dia, atrasadas, agenda e KPIs do dia |
| Atividades | Visões diária, semanal, mensal, quadro de status (kanban) e lista; filtros |
| Cronômetro | Iniciar, pausar e parar por atividade; um ativo por vez; lançamento manual de tempo |
| Calendário | Visão mensal, compromissos por tipo, prazos de atividades, importação de `.ics` (Outlook/Teams) |
| Indicadores | Taxa de conclusão, horas por dia e categoria, estimado × realizado, planejado × concluído |
| Relatórios | Atividades, apontamento de horas e resumo por categoria; exportação CSV e impressão/PDF |
| Configurações | Perfil, senha, categorias, backup/restauração em JSON |

Status das atividades: **A realizar**, **Em andamento**, **Impedido** (com motivo obrigatório), **Cancelado**, **Concluído**.

## Publicação no GitHub Pages

1. Envie `index.html`, `.nojekyll` e este `README.md` para a raiz do repositório.
2. Em **Settings → Pages**, selecione *Deploy from a branch*, branch `main`, pasta `/ (root)`.
3. O portal fica disponível em `https://<usuario-ou-org>.github.io/<repositorio>/`.

## Onde ficam os dados — leia antes de usar

- **Os dados não ficam no GitHub.** Cada pessoa que abre o portal tem os próprios dados salvos no `localStorage` do navegador dela. O repositório guarda apenas o código.
- **O login é local.** Ele separa usuários no mesmo navegador, mas não é autenticação corporativa: não há recuperação de senha nem controle de acesso real. Não registre informações sensíveis ou dados pessoais de terceiros (LGPD).
- **Mesma origem dos outros apps.** Todos os sites publicados em `https://<usuario-ou-org>.github.io/` compartilham o mesmo `localStorage`. As chaves deste portal começam com `pa_`, o que evita colisão, mas qualquer outro app publicado nesse domínio consegue ler esses dados.
- **Trocar de endereço não leva os dados junto.** Ao migrar do arquivo local (`C:\Portal_Automacao`) para o GitHub Pages, use *Configurações → Exportar backup* na versão antiga e *Restaurar backup* na nova.
- **Faça backup periódico.** Limpar os dados do navegador apaga tudo.

## Evolução sugerida

Para uso compartilhado pela equipe (visão do CoE, dados entre computadores): persistência em backend (ex.: Supabase) e login Microsoft (Entra ID), mantendo esta interface.
