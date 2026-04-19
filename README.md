# AI Agents avec LangChain et LangGraph

Création et gestion d'agents d'intelligence artificielle en utilisant [LangChain](https://python.langchain.com/) et [LangGraph](https://python.langchain.com/v0.1/docs/langgraph/). Le notebook `sma-langchain.ipynb` illustre plusieurs concepts clés et cas d'usage allant de la création d'un agent simple jusqu'à l'implémentation de fonctionnalités avancées (mémoire, outils externes, middlewares, sécurité).

## Installation & Configuration

Pour initialiser le projet et installer les dépendances nécessaires, utilisez `uv` :

```shell
uv init
uv venv
source .venv/bin/activate
uv add ipykernel langchain langchain-openai langchain-ollama python-dotenv langgraph ddgs langchain_tavily langchain_experimental
```

*Note : Assurez-vous d'avoir un fichier `.env` configuré à la racine avec vos clés d'API (ex: `OPENAI_API_KEY`, `TAVILY_API_KEY`).*

## Contexte & Cas d'Usage (Notebook)

Le notebook `sma-langchain.ipynb` est divisé en plusieurs sections pratiques, mettant en évidence les capacités modernes des agents :

### 1. Création d'un Agent Simple
- **Objectif :** Initialiser un agent conversationnel basique avec `ChatOpenAI`.
- **Cas d'usage :** Construire un assistant utile capable de répondre à des questions simples avec un prompt système défini.

### 2. Gestion Dynamique du Modèle
- **Objectif :** Sélectionner dynamiquement le LLM (ex: GPT-4o vs GPT-4o-mini) selon le contexte de l'environnement (`test` ou `prod`) via des middlewares.
- **Cas d'usage :** Optimiser les coûts et les performances. Utiliser un modèle plus puissant en production ou pour des tâches complexes, et un modèle plus léger pour les tests ou les tâches simples.

### 3. Ajout de Mémoire à l'Agent
- **Objectif :** Doter l'agent d'une mémoire persistante grâce à `InMemorySaver` de LangGraph.
- **Cas d'usage :** Permettre à l'agent de se souvenir du contexte de la conversation (par exemple, le nom de l'utilisateur) tout au long des différents échanges dans une même session (Thread ID).

### 4. Intégration d'Outils Personnalisés (Tools)
- **Objectif :** Fournir à l'agent des capacités externes via le décorateur `@tool`.
- **Cas d'usage :** 
  - Obtenir la météo (`get_weather`).
  - Récupérer les informations d'un employé depuis une base de données factice (`get_employee_info`).
  - Effectuer une recherche d'actualités (`search`).

### 5. Utilisation d'Outils Prédéfinis
- **DuckDuckGo (`web_search`) :** Permettre à l'agent d'effectuer des recherches sur le web de manière gratuite.
- **Tavily (`search_web_with_tavily`) :** Offrir des capacités de recherche web avancées optimisées pour les LLMs.
- **PythonREPLTool :** Donner à l'agent la capacité de générer et d'exécuter du code Python directement (utile pour des calculs, du tri, ou des traitements de données complexes - *à utiliser avec précaution et isolation*).

### 6. Middlewares Avancés & Sécurité (Guardrails)
- **Modèle Dynamique :** Router les requêtes vers différents LLMs en fonction de l'état de la conversation ou de la criticité.
- **Détection des PII (Guardrails) :** Intercepter et masquer/bloquer les informations sensibles (adresses email, numéros de carte de crédit, clés API) avant qu'elles ne soient envoyées au LLM via `PIIMiddleware`.
- **Human-in-the-loop (HITL) :** Mettre l'agent en pause et demander l'approbation humaine avant l'exécution d'actions critiques (ex: envoi d'email).
- **Gestion des erreurs d'outils (`handle_tool_errors`) :** Intercepter les plantages des outils pour renvoyer des messages d'erreur constructifs à l'agent, lui permettant de s'auto-corriger.
