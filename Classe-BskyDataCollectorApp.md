## `BskyDataCollectorApp`
Esta é a classe principal que encapsula toda a lógica da aplicação e os elementos da interface do utilizador do Streamlit.

**Inicialização (`__init__`):**
* Define a configuração da página do Streamlit (título e layout).
* Define um caminho SVG para o logótipo do Bluesky, que é usado na interface.
* Inicializa as variáveis de estado da sessão do Streamlit (ver seção 2.2).
* Inicializa `resolver_cache` (uma cache em memória para resolução de DID).
* Inicializa `sentiment_pipeline` como `None`; será carregado sob demanda quando a análise de sentimentos for solicitada.





