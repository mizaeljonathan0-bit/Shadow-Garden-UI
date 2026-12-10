# Shadow Garden UI

Painel Luau independente para servir como base visual em projetos e jogos diferentes.

## O que está incluído
- Janela principal com tema escuro e detalhes roxos neon.
- Menu lateral e navegação entre páginas.
- Botão para minimizar e restaurar.
- Notificações simples.
- Configuração de tamanho.
- Módulos separados para facilitar futuras personalizações.

## Estrutura
- `Main.lua`: ponto de entrada.
- `Config/`: cores e tema.
- `Panels/`: estrutura do painel e componentes reutilizáveis.
- `Animacoes/`: efeitos visuais.
- `Sistemas/`: navegação, configurações e notificações.

Não há automações específicas de jogos neste repositório.

## Compilar no Termux
Na pasta do projeto, execute:

```bash
npx -y @oneshot101/luau-bundler --src . --out bundle_final.lua --entry Main
```

Se o ambiente de execução exigir caminhos de require em texto, adapte os caminhos do bundle após a compilação. O arquivo `bundle_final.lua` é gerado localmente e não precisa ser versionado neste repositório.

## Uso
Use `Main.lua` como entrada do projeto e mantenha novas funções em módulos próprios. Conecte os módulos ao `Main.lua` quando quiser adicionar recursos.
