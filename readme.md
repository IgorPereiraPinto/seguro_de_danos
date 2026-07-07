# Seguro de Danos — Estudo para Certificação

Material de estudo interativo para o curso obrigatório de **Seguro de Danos**, desenvolvido para apoiar a preparação para a certificação e a atuação como multiplicador interno na **Itaú Seguros PF**.

## Sobre o projeto

Este repositório contém uma ferramenta de estudo em HTML (arquivo único, sem dependências externas de build) que organiza o conteúdo do curso em formato de questionário com respostas recolhíveis, seguindo uma progressão de 4 níveis de aprendizado: memorização, compreensão, aplicação prática e revisão para multiplicador.

O objetivo é permitir fixação rápida dos conceitos, consulta às fórmulas de cálculo de indenização e revisão final antes da avaliação, tudo em um único arquivo que roda direto no navegador.

## Conteúdo abordado

O questionário está organizado nos seguintes temas, na mesma estrutura do material original do curso:

1. Condições Contratuais do Grupo Patrimonial
2. O Produto de Seguro de Danos e seus Elementos
3. Formas de Contratação (Risco Total, Risco Relativo e Risco Absoluto)
4. Seguros de Grandes Riscos do Grupo Patrimonial (Resolução CNSP 407/2021)
5. O Sinistro e seus Processos
6. Variáveis Técnicas de Sinistro (franquia, POS, Valor Atual x Valor de Novo)

Além dos temas, o material inclui:

- **Fórmulas e Exemplos Práticos** — ficha de consulta rápida com todas as fórmulas de cálculo de indenização do curso.
- **Simulado Final** — 18 perguntas mistas de todos os temas, para revisão antes da prova.
- **Apresentação Seguro de Danos** — transcrição integral dos slides do material original, para consulta lado a lado com o questionário.

## Funcionalidades

- [x] Perguntas e respostas recolhíveis, organizadas por tema e por nível de dificuldade
- [x] Busca por palavra-chave em todo o conteúdo (perguntas, fórmulas e slides)
- [x] Contador de progresso (perguntas já revisadas)
- [x] Botões de "abrir todas" / "fechar todas" por tema
- [x] Menu lateral fixo com rolagem própria, independente da rolagem da página
- [x] Layout responsivo (desktop e celular)
- [x] Identidade visual da Itaú Seguros (laranja + azul-marinho institucional)

## Como usar

1. Baixe ou clone este repositório.
2. Abra o arquivo `.html` diretamente em qualquer navegador (Chrome, Edge, Safari).
3. Navegue pelo menu lateral para pular entre temas, fórmulas, simulado e a apresentação completa.
4. Use o campo de busca no topo da página para localizar um termo específico (ex.: `rateio`, `POS`, `sub-rogação`, `VRD`).

Não é necessário instalar nada nem rodar servidor local — é um arquivo único, autossuficiente.

### Publicar via GitHub Pages (opcional)

Para acessar o material por um link direto (sem precisar baixar o arquivo), é possível ativar o GitHub Pages nas configurações do repositório (`Settings > Pages`), apontando para a branch `main` e a raiz do projeto.

## Estrutura do projeto

```
seguro_de_danos/
├── readme.md
└── questionario-seguro-danos-itau.html
```

## Tecnologias utilizadas

- HTML5, CSS3 (variáveis CSS, grid e flexbox) e JavaScript puro (sem frameworks)
- Google Fonts (Sora e Inter)

## Fonte do conteúdo original

Conteúdo baseado no material do curso **Seguros de Danos**, da Escola de Negócios e Seguros (ENS), ministrado pelo Prof. Ildebrando Neres.

## Uso

Material de estudo pessoal, organizado para fins de certificação e capacitação interna. Não possui vínculo oficial com a Itaú Seguros ou com a ENS.

## Autor

Igor Pereira Pinto — Analista de Dados / BI Sênior, Itaú Seguros PF.
