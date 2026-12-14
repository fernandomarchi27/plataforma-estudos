# Estudo — sua central pessoal

Aplicação web responsiva (React + TypeScript + Vite), com aparência de aplicativo e estrutura PWA.

## O que funciona nesta versão

- Dashboard com resumo de estudos, tarefas do dia e compromissos próximos.
- Registro, edição e exclusão de sessões de estudo.
- Matérias editáveis.
- Simulados com total de questões, acertos, erros, tempo e nota.
- Caderno de erros com motivo e explicação.
- Revisões com data e situação.
- Calendário mensal e compromissos.
- Planejamento de tarefas com conclusão e filtros.
- Pomodoro configurável (5, 25 ou 45 minutos).
- Anotações e redações com rascunhos e notas por competência.
- Metas com acompanhamento numérico.
- Estatísticas calculadas a partir dos registros preenchidos.
- Busca em estudos, notas e eventos.
- Temas claro, escuro azulado e automático.
- Cores de destaque, cor personalizada, papel de parede e densidade da interface.
- Persistência local no navegador.
- Exportação e importação de backup JSON.
- Layout adaptado para desktop, celular e tablet; manifesto e service worker iniciais para PWA.

## Importante sobre nuvem e sincronização

Esta entrega salva os dados no navegador/dispositivo em que a plataforma é usada. Ela ainda não tem login nem sincronização automática entre aparelhos. Para ativar isso de forma real, é necessário criar um projeto Supabase, configurar as chaves públicas no ambiente e implementar/testar autenticação, políticas de segurança (RLS), Storage e sincronização. Não coloque chaves secretas no código do navegador. Até essa etapa, use **Ajustes → Exportar backup** e **Importar backup** para transferir seus dados manualmente.

## Como executar no computador

1. Instale Node.js LTS (versão 20 ou superior).
2. Extraia o ZIP.
3. Abra a pasta `plataforma-estudos` no terminal.
4. Execute:

   ```bash
   npm install
   npm run dev
   ```

5. Abra o endereço local informado pelo Vite, normalmente `http://localhost:5173`.

Para gerar os arquivos de produção:

```bash
npm run build
npm run preview
```

## Como acessar pelo celular

Para instalar como PWA, primeiro publique a aplicação em uma hospedagem HTTPS (por exemplo, Cloudflare Pages ou Vercel). Depois abra o endereço no celular e use “Adicionar à tela inicial” ou “Instalar aplicativo”. O PWA desta versão é uma base inicial; teste a instalação e o comportamento offline após a publicação.

## Próxima etapa técnica recomendada

Configurar Supabase para conta individual, sincronização entre dispositivos, anexos e recuperação de dados. Isso exige credenciais/projeto criados pelo proprietário. Também é recomendável testar conflitos de edição em dois aparelhos antes de confiar na sincronização.
