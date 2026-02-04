# Product Requirements Document (PRD) - Viral Hunter Chrome Extension

## 1. Visão Geral do Produto
**Nome:** Viral Hunter: Small Channel Analyzer
**Objetivo:** Uma extensão do Chrome que auxilia criadores de conteúdo e estrategistas a identificar vídeos virais em canais pequenos e recentes no YouTube. A ferramenta destaca "anomalias" de performance (vídeos com muito mais views que inscritos) e limpa a interface de busca para focar apenas em canais "underdog".

## 2. Personas
*   **O Estrategista de Conteúdo:** Busca inspiração em canais que estão crescendo organicamente sem uma base de fãs pré-existente.
*   **O Novo Youtuber:** Quer encontrar nichos de baixa concorrência onde vídeos estão "explodindo" recentemente.

## 3. Funcionalidades Principais (Features)

### 3.1. Filtro "Underdog" (Caçador de Novatos)
Permite ao usuário definir rapidamente um teto de inscritos para os resultados da busca e recomendações.
*   **Seletor de Filtro:** Dropdown ou botões rápidos na interface da extensão/página.
*   **Opções de Filtro (Mando do Usuário):**
    *   < 30k Inscritos
    *   < 10k Inscritos
    *   < 5k Inscritos
    *   < 2k Inscritos
*   **Comportamento:** Ao ativar um filtro, a extensão deve ocultar ou tornar translúcidos (fail-state visual) os canais e vídeos que excedem o limite de inscritos selecionado. O foco deve ser destacar o que sobra.

### 3.2. Overlay de Performance (Badges Visuais)
Injeção de indicadores visuais diretamente sobre as thumbnails dos vídeos no YouTube (Home, Busca, Sidebar).
*   **Cálculo:** Razão = `(Visualizações do Vídeo / Inscritos do Canal) * 100`
*   **Badges:**
    *   🟢 **Super Viral (Ouro):** Razão > 1000% (10x mais views que subs). *Ex: Canal com 1k subs, vídeo com 10k views.*
    *   🟡 **Trending (Prata):** Razão > 300% (3x mais views que subs).
    *   ⚪ **Normal:** Razão < 300% (Não exibe badge ou exibe neutro).
*   **Tooltip:** Ao passar o mouse sobre o badge, exibir popup com detalhes:
    *   "Canal com X inscritos"
    *   "Criado em [Data]" (Idade do canal).

### 3.3. Indicador de Canal Novo
Destacar visualmente canais criados há menos de 1 ano.
*   **Ícone de "Novo":** Um ícone de bebê, planta nascendo ou texto "NEW" ao lado do nome do canal se `Data de Criação < 12 meses`.

## 4. Requisitos Técnicos

### 4.1. Coleta de Dados
A extensão precisará coletar dados que nem sempre estão visíveis no card do vídeo (ex: data exata de criação do canal, contagem exata de subs para canais menores se estiver arredondado).
*   **API do YouTube (Data API v3):** *Considerar uso para precisão, mas atentar para cotas.*
*   **Scraping do DOM/Página do Canal:** Método preferencial inicial para evitar custos de API, acessando a página "About" do canal em background quando necessário (lazy loading).

### 4.2. Interface do Usuário (UI)
*   **Painel de Controle:** Popup da extensão ao clicar no ícone do Chrome.
    *   Toggle Geral (On/Off).
    *   Seleção de Filtro de Inscritos.
*   **Injeção no DOM:** Estilos CSS leves para não afetar a performance de carregamento do YouTube.

## 5. Casos de Uso (User Stories)

1.  **Usuário Ricardo busca "Meditação":** Ele define o filtro para "< 5k Subs". A página recarrega/atualiza. Todos os canais gigantes (ex: canais oficiais de música, grandes gurus) desaparecem. Ele vê um vídeo com badge 🟢 **Super Viral**: um canal de 2k inscritos com um vídeo de 500k views sobre "Frequências de Cura". Ele clica para analisar o que deu certo.

## 6. Próximos Passos (Roadmap de Desenvolvimento)
1.  **Setup do Projeto:** Criar estrutura básica da extensão (Manifest v3, React ou Vanilla JS).
2.  **Core Logic:** Implementar script de leitura de views e subs da página atual.
3.  **Implementar Filtros:** Lógica para esconder elementos do DOM baseada nos dados.
4.  **Implementar Badges:** Inserção visual dos scores.

---
**Status:** Aguardando Aprovação Final para Início do Desenvolvimento.
