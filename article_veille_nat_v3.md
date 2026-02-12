# 🔍 Veille IA | NVIDIA NeMo Agent Toolkit — La brique qui manquait à notre LLM-as-a-Service

**#IA #Agents #NVIDIA #VeilleTechno #CAGIP**

---

Chers collègues,

Vous le savez, CA-GIP opère déjà une plateforme **LLM-as-a-Service** basée sur l'écosystème NVIDIA, avec des modèles inférés et entraînés en interne. Aujourd'hui, je souhaite vous présenter la brique suivante de cet écosystème : **NVIDIA NeMo Agent Toolkit (NAT)**.

## De quoi parle-t-on ?

Nos LLMs savent répondre à des questions. Mais pour automatiser de vrais processus métier, il faut aller plus loin : des **agents IA** capables de raisonner, d'enchaîner des actions, d'interroger nos bases de données et de collaborer entre eux.

NeMo Agent Toolkit est le framework open-source de NVIDIA pour **construire, orchestrer et industrialiser ces agents**. Il s'inscrit dans la continuité directe de la stack NVIDIA que nous utilisons déjà.

## Pourquoi c'est la suite logique de notre plateforme ?

**On capitalise sur nos investissements existants** — NAT se connecte nativement à NVIDIA NIM, la même technologie qui alimente notre offre LLM-as-a-Service. Nos modèles déployés en interne deviennent directement exploitables par des agents, sans migration ni refonte.

**On passe du "chat" à l'action** — Aujourd'hui, nos utilisateurs posent des questions à un chatbot sécurisé. Avec NAT, on peut construire des agents qui vont plus loin : interroger plusieurs sources, exécuter des actions, enchaîner des étapes de raisonnement et rendre un résultat structuré.

**On orchestre sans s'enfermer** — NAT ne remplace pas les frameworks de développement d'agents. Il permet de les faire cohabiter : un agent LangChain, un agent Python maison, un outil externe… tout est connecté via une simple configuration. L'approche est pragmatique et non intrusive.

**On garde le contrôle** — Observabilité intégrée pour voir ce que font les agents, combien ça coûte, où sont les lenteurs. Système d'évaluation pour mesurer la qualité des réponses. Sécurité native avec authentification et exécution isolée. Exactement ce qu'il faut pour un environnement bancaire.

**On optimise nos GPUs mutualisés** — NAT inclut un outil de dimensionnement qui analyse les performances réelles de nos agents pour déterminer la taille de cluster GPU optimale. Cela s'intègre directement dans notre logique de facturation à l'heure de consommation GPU.

## Les protocoles qui font la différence

NAT supporte deux standards ouverts essentiels pour des architectures multi-agents en entreprise :

- **MCP (Model Context Protocol)** — Permet à un agent d'utiliser des outils distants ou d'exposer ses propres outils à d'autres. NAT fonctionne en client ET en serveur MCP.
- **A2A (Agent-to-Agent)** — Protocole de la Linux Foundation pour que des agents se découvrent et collaborent entre eux, avec authentification. Idéal pour des équipes d'agents spécialisés.

## Et concrètement ?

On pourrait par exemple construire un agent qui, à partir d'une demande en langage naturel, va interroger notre Flexible Lakehouse, croiser avec des données de notre base vectorielle PGVector, et produire un rapport structuré — le tout en restant dans notre périmètre sécurisé, sur nos infrastructures.

## Pour aller plus loin

- 📖 Documentation : https://docs.nvidia.com/nemo/agent-toolkit/latest/
- 💻 Code source : https://github.com/NVIDIA/NeMo-Agent-Toolkit
- 🎓 Cours gratuit (1h) : https://www.deeplearning.ai/short-courses/nvidia-nat-making-agents-reliable/

## Mon avis

NAT est **l'extension naturelle de notre plateforme LLM-as-a-Service**. On a les modèles, on a les GPUs, on a l'infrastructure — il nous manquait le cadre pour orchestrer des agents de façon industrielle. NVIDIA le propose dans un toolkit open-source, cohérent avec ce qu'on utilise déjà. C'est le bon moment pour l'évaluer.

---

*Intéressés par une démo ou un POC ? N'hésitez pas à me contacter.*

*Julien — Cloud & AI Architect*
