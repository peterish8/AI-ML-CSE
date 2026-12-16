<p align="center">
  <img src="../assets/hero-banner.svg" width="100%" alt="AI and ML from zero, explained on a chalkboard">
</p>

# Semester 3: B.Tech AI/ML

Video lessons for every semester 3 subject, drawn on a chalkboard and voiced in plain English. Each video takes one topic, starts from zero and explains it in depth, with a few jokes along the way. Every video has an English subtitle file.

## How to watch

1. Open an episode from the tables below.
2. Press **View raw** or the download button. GitHub often won't play big videos in the page.
3. Subtitles live in each subject's `subtitles/` folder, with the same name as the video. Download the `.srt` and add it in your player (in VLC: **Subtitle > Add Subtitle File**).

## Subjects

| Subject | Series | Episodes | Ready |
|---|---|---|---|
| Fundamentals of Data Science | [Data Science from Zero](#data-science-from-zero) | 24 | 24 |
| Full Stack Web Development | [Full Stack from Zero](#full-stack-from-zero) | 22 | 22 |
| Mathematics for AI/ML - II | [ML Maths from Zero](#ml-maths-from-zero) | 15 | 15 |
| Advanced Programming with GO | [Go from Zero](#go-from-zero) | 20 | 0 |
| Introduction to AI Applications & GenAI Systems | [Build with GenAI from Zero](#build-with-genai-from-zero) | 13 | 5 |

Go is still to come.

## Data Science from Zero

**Fundamentals of Data Science** · folder [`Data-Science/`](Data-Science/)

Twenty-four episodes, from 'what is machine learning' to tuned ensembles, clustering and two mini projects. Every algorithm is shown on a tiny dataset first, then in five lines of scikit-learn.

| # | Episode | Length | Video | Subtitles |
|---|---|---|---|---|
| 1 | What data science really is: the lifecycle and the kinds of ML problems | 11:56 | [Watch](Data-Science/ep01-what-data-science-really-is.mp4) | [srt](Data-Science/subtitles/ep01-what-data-science-really-is.srt) |
| 2 | Simple linear regression: fitting the best straight line | 11:42 | [Watch](Data-Science/ep02-simple-linear-regression.mp4) | [srt](Data-Science/subtitles/ep02-simple-linear-regression.srt) |
| 3 | Multiple linear regression and how to grade it: R², RMSE, MAE and residuals | 12:27 | [Watch](Data-Science/ep03-multiple-linear-regression.mp4) | [srt](Data-Science/subtitles/ep03-multiple-linear-regression.srt) |
| 4 | Overfitting, bias-variance and regularisation: Ridge, Lasso and ElasticNet | 12:37 | [Watch](Data-Science/ep04-overfitting-bias-variance-and-regularisation.mp4) | [srt](Data-Science/subtitles/ep04-overfitting-bias-variance-and-regularisation.srt) |
| 5 | Logistic regression and imbalanced data: sigmoid, boundaries and SMOTE | 13:10 | [Watch](Data-Science/ep05-logistic-regression-and-imbalanced-data.mp4) | [srt](Data-Science/subtitles/ep05-logistic-regression-and-imbalanced-data.srt) |
| 6 | Grading a classifier: accuracy, precision, recall, F1 and ROC-AUC | 12:22 | [Watch](Data-Science/ep06-grading-a-classifier.mp4) | [srt](Data-Science/subtitles/ep06-grading-a-classifier.srt) |
| 7 | Distance and K-Nearest Neighbours: Euclidean, Manhattan and cosine | 12:04 | [Watch](Data-Science/ep07-distance-and-k-nearest-neighbours.mp4) | [srt](Data-Science/subtitles/ep07-distance-and-k-nearest-neighbours.srt) |
| 8 | Decision trees and regression trees: Gini, entropy, depth and pruning | 12:09 | [Watch](Data-Science/ep08-decision-trees-and-regression-trees.mp4) | [srt](Data-Science/subtitles/ep08-decision-trees-and-regression-trees.srt) |
| 9 | Support vector machines: margins and the kernel trick | 12:18 | [Watch](Data-Science/ep09-support-vector-machines.mp4) | [srt](Data-Science/subtitles/ep09-support-vector-machines.srt) |
| 10 | Naive Bayes: Gaussian, Multinomial and Bernoulli | 12:49 | [Watch](Data-Science/ep10-naive-bayes.mp4) | [srt](Data-Science/subtitles/ep10-naive-bayes.srt) |
| 11 | Bagging and random forests: the wisdom of crowds | 12:18 | [Watch](Data-Science/ep11-bagging-and-random-forests.mp4) | [srt](Data-Science/subtitles/ep11-bagging-and-random-forests.srt) |
| 12 | Boosting: AdaBoost and gradient boosting | 12:20 | [Watch](Data-Science/ep12-boosting.mp4) | [srt](Data-Science/subtitles/ep12-boosting.srt) |
| 13 | XGBoost and LightGBM: boosting for real-world data | 12:41 | [Watch](Data-Science/ep13-xgboost-and-lightgbm.mp4) | [srt](Data-Science/subtitles/ep13-xgboost-and-lightgbm.srt) |
| 14 | Voting, stacking and blending: combining different models | 12:07 | [Watch](Data-Science/ep14-voting-stacking-and-blending.mp4) | [srt](Data-Science/subtitles/ep14-voting-stacking-and-blending.srt) |
| 15 | Unsupervised learning and the curse of dimensionality | 12:24 | [Watch](Data-Science/ep15-unsupervised-learning.mp4) | [srt](Data-Science/subtitles/ep15-unsupervised-learning.srt) |
| 16 | K-Means: clustering, K-Means++, the elbow and the silhouette | 12:22 | [Watch](Data-Science/ep16-k-means.mp4) | [srt](Data-Science/subtitles/ep16-k-means.srt) |
| 17 | Hierarchical clustering and DBSCAN | 12:24 | [Watch](Data-Science/ep17-hierarchical-clustering-and-dbscan.mp4) | [srt](Data-Science/subtitles/ep17-hierarchical-clustering-and-dbscan.srt) |
| 18 | Gaussian mixture models and cluster validation | 12:12 | [Watch](Data-Science/ep18-gaussian-mixture-models-and-cluster-validation.mp4) | [srt](Data-Science/subtitles/ep18-gaussian-mixture-models-and-cluster-validation.srt) |
| 19 | PCA and SVD in practice: scree plots and reconstruction error | 12:07 | [Watch](Data-Science/ep19-pca-and-svd-in-practice.mp4) | [srt](Data-Science/subtitles/ep19-pca-and-svd-in-practice.srt) |
| 20 | t-SNE and UMAP: drawing high-dimensional data | 12:01 | [Watch](Data-Science/ep20-t-sne-and-umap.mp4) | [srt](Data-Science/subtitles/ep20-t-sne-and-umap.srt) |
| 21 | Anomaly detection: z-scores, IQR and Isolation Forest | 12:06 | [Watch](Data-Science/ep21-anomaly-detection.mp4) | [srt](Data-Science/subtitles/ep21-anomaly-detection.srt) |
| 22 | Association rules: market baskets, Apriori and FP-Growth | 12:24 | [Watch](Data-Science/ep22-association-rules.mp4) | [srt](Data-Science/subtitles/ep22-association-rules.srt) |
| 23 | Hyperparameter tuning: grid search, random search and Optuna | 12:01 | [Watch](Data-Science/ep23-hyperparameter-tuning.mp4) | [srt](Data-Science/subtitles/ep23-hyperparameter-tuning.srt) |
| 24 | Two mini projects: customer segmentation and document clustering | 13:55 | [Watch](Data-Science/ep24-two-mini-projects.mp4) | [srt](Data-Science/subtitles/ep24-two-mini-projects.srt) |

## Full Stack from Zero

**Full Stack Web Development** · folder [`Full-Stack/`](Full-Stack/)

Twenty-two episodes: two catch-up episodes for React and the Node/Mongo backend, then Redux, performance, advanced MongoDB, real-time features, WebRTC, and nine episodes of system design up to distributed systems and CAP.

| # | Episode | Length | Video | Subtitles |
|---|---|---|---|---|
| 1 | React catch-up from zero: components, useState, useEffect, useRef and Context | 12:04 | [Watch](Full-Stack/ep01-react-catch-up-from-zero.mp4) | [srt](Full-Stack/subtitles/ep01-react-catch-up-from-zero.srt) |
| 2 | Backend catch-up: Express middleware, Mongoose CRUD and JWT tokens | 12:08 | [Watch](Full-Stack/ep02-backend-catch-up.mp4) | [srt](Full-Stack/subtitles/ep02-backend-catch-up.srt) |
| 3 | Redux Toolkit: store, slices, Provider, useSelector, useDispatch and DevTools | 11:54 | [Watch](Full-Stack/ep03-redux-toolkit.mp4) | [srt](Full-Stack/subtitles/ep03-redux-toolkit.srt) |
| 4 | Async Redux: createAsyncThunk and RTK Query | 11:51 | [Watch](Full-Stack/ep04-async-redux.mp4) | [srt](Full-Stack/subtitles/ep04-async-redux.srt) |
| 5 | Advanced React hooks: useCallback, useMemo, useReducer, useTransition, useDeferredValue and useId | 11:30 | [Watch](Full-Stack/ep05-advanced-react-hooks.mp4) | [srt](Full-Stack/subtitles/ep05-advanced-react-hooks.srt) |
| 6 | Code splitting and bundle size: React.lazy, Suspense, import(), tree shaking and Vite | 11:52 | [Watch](Full-Stack/ep06-code-splitting-and-bundle-size.mp4) | [srt](Full-Stack/subtitles/ep06-code-splitting-and-bundle-size.srt) |
| 7 | Advanced Mongoose: hooks, virtuals, methods, discriminators and transactions | 12:01 | [Watch](Full-Stack/ep07-advanced-mongoose.mp4) | [srt](Full-Stack/subtitles/ep07-advanced-mongoose.srt) |
| 8 | MongoDB aggregation pipelines: $match to $facet | 11:25 | [Watch](Full-Stack/ep08-mongodb-aggregation-pipelines.mp4) | [srt](Full-Stack/subtitles/ep08-mongodb-aggregation-pipelines.srt) |
| 9 | Data validation: JSON Schema, Mongoose validators and Zod | 11:43 | [Watch](Full-Stack/ep09-data-validation.mp4) | [srt](Full-Stack/subtitles/ep09-data-validation.srt) |
| 10 | Data modelling and indexing in MongoDB: embed or reference, and explain() | 11:42 | [Watch](Full-Stack/ep10-data-modelling-and-indexing-in-mongodb.mp4) | [srt](Full-Stack/subtitles/ep10-data-modelling-and-indexing-in-mongodb.srt) |
| 11 | Node.js streams, worker threads and the cluster module | 11:24 | [Watch](Full-Stack/ep11-node-js-streams-worker-threads.mp4) | [srt](Full-Stack/subtitles/ep11-node-js-streams-worker-threads.srt) |
| 12 | WebSockets and Socket.IO: rooms, namespaces, broadcasting and auth | 11:19 | [Watch](Full-Stack/ep12-websockets-and-socket-io.mp4) | [srt](Full-Stack/subtitles/ep12-websockets-and-socket-io.srt) |
| 13 | Server-Sent Events and choosing a protocol: SSE, WebSockets, WebRTC or polling | 11:12 | [Watch](Full-Stack/ep13-server-sent-events.mp4) | [srt](Full-Stack/subtitles/ep13-server-sent-events.srt) |
| 14 | Building real-time features: chat, typing, presence and notifications | 11:31 | [Watch](Full-Stack/ep14-building-real-time-features.mp4) | [srt](Full-Stack/subtitles/ep14-building-real-time-features.srt) |
| 15 | WebRTC: peer-to-peer video and data, from getUserMedia to TURN | 11:04 | [Watch](Full-Stack/ep15-webrtc.mp4) | [srt](Full-Stack/subtitles/ep15-webrtc.srt) |
| 16 | Database schema design: ER diagrams, keys, normalisation and query speed | 11:37 | [Watch](Full-Stack/ep16-database-schema-design.mp4) | [srt](Full-Stack/subtitles/ep16-database-schema-design.srt) |
| 17 | What happens when you type a URL: DNS, TCP, TLS, HTTP and reverse proxies | 11:16 | [Watch](Full-Stack/ep17-what-happens-when-you-type-a-url.mp4) | [srt](Full-Stack/subtitles/ep17-what-happens-when-you-type-a-url.srt) |
| 18 | Scaling compute: monolith vs distributed, vertical vs horizontal, load balancers and serverless | 10:47 | [Watch](Full-Stack/ep18-scaling-compute.mp4) | [srt](Full-Stack/subtitles/ep18-scaling-compute.srt) |
| 19 | Scaling data: replication, sharding, SQL vs NoSQL and Redis caching | 10:39 | [Watch](Full-Stack/ep19-scaling-data.mp4) | [srt](Full-Stack/subtitles/ep19-scaling-data.srt) |
| 20 | From 0 to 1 million users: scaling step by step | 10:35 | [Watch](Full-Stack/ep20-from-0-to-1-million-users.mp4) | [srt](Full-Stack/subtitles/ep20-from-0-to-1-million-users.srt) |
| 21 | Queues, CDNs and the edge: async work and architectural trade-offs | 10:24 | [Watch](Full-Stack/ep21-queues-cdns-and-the-edge.mp4) | [srt](Full-Stack/subtitles/ep21-queues-cdns-and-the-edge.srt) |
| 22 | Distributed systems and the CAP theorem | 10:18 | [Watch](Full-Stack/ep22-distributed-systems-and-the-cap-theorem.mp4) | [srt](Full-Stack/subtitles/ep22-distributed-systems-and-the-cap-theorem.srt) |

## ML Maths from Zero

**Mathematics for AI/ML - II** · folder [`Maths-for-AI-ML-II/`](Maths-for-AI-ML-II/)

Fifteen episodes that start from 'what is a distribution' and end at the loss functions inside real neural networks. Stats first, then calculus, then linear algebra, then the probability that deep learning runs on.

| # | Episode | Length | Video | Subtitles |
|---|---|---|---|---|
| 1 | Distributions in real data: normal, binomial and Poisson | 12:30 | [Watch](Maths-for-AI-ML-II/ep01-distributions-in-real-data.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep01-distributions-in-real-data.srt) |
| 2 | Sampling, standard error, the CLT and confidence intervals | 10:56 | [Watch](Maths-for-AI-ML-II/ep02-sampling-standard-error-the-clt.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep02-sampling-standard-error-the-clt.srt) |
| 3 | Hypothesis testing from zero: null, p-value, errors and the z-test | 9:49 | [Watch](Maths-for-AI-ML-II/ep03-hypothesis-testing-from-zero.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep03-hypothesis-testing-from-zero.srt) |
| 4 | t-tests: one-sample and two-sample, with worked examples | 7:51 | [Watch](Maths-for-AI-ML-II/ep04-t-tests.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep04-t-tests.srt) |
| 5 | Chi-square and ANOVA: testing categories and many groups | 7:38 | [Watch](Maths-for-AI-ML-II/ep05-chi-square-and-anova.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep05-chi-square-and-anova.srt) |
| 6 | Partial derivatives and the gradient: which way is uphill | 6:55 | [Watch](Maths-for-AI-ML-II/ep06-partial-derivatives-and-the-gradient.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep06-partial-derivatives-and-the-gradient.srt) |
| 7 | The Jacobian and the Hessian: many outputs and curvature | 6:38 | [Watch](Maths-for-AI-ML-II/ep07-the-jacobian-and-the-hessian.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep07-the-jacobian-and-the-hessian.srt) |
| 8 | Integration for ML: area, expectations and the Gaussian integral | 6:48 | [Watch](Maths-for-AI-ML-II/ep08-integration-for-ml.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep08-integration-for-ml.srt) |
| 9 | Chain rule and backpropagation: how neural networks learn | 6:33 | [Watch](Maths-for-AI-ML-II/ep09-chain-rule-and-backpropagation.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep09-chain-rule-and-backpropagation.srt) |
| 10 | LU and QR decomposition: breaking matrices into easy parts | 6:09 | [Watch](Maths-for-AI-ML-II/ep10-lu-and-qr-decomposition.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep10-lu-and-qr-decomposition.srt) |
| 11 | Eigendecomposition and SVD: the matrix decompositions ML runs on | 7:15 | [Watch](Maths-for-AI-ML-II/ep11-eigendecomposition-and-svd.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep11-eigendecomposition-and-svd.srt) |
| 12 | PCA step by step: squeezing data without losing the story | 6:07 | [Watch](Maths-for-AI-ML-II/ep12-pca-step-by-step.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep12-pca-step-by-step.srt) |
| 13 | Training that works: learning rates, saddle points and exploding gradients | 7:11 | [Watch](Maths-for-AI-ML-II/ep13-training-that-works.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep13-training-that-works.srt) |
| 14 | Gaussian, Bernoulli, categorical and softmax: probability in model outputs | 6:29 | [Watch](Maths-for-AI-ML-II/ep14-gaussian-bernoulli-categorical-and-softmax.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep14-gaussian-bernoulli-categorical-and-softmax.srt) |
| 15 | Entropy, cross-entropy and KL divergence: the losses behind deep learning | 6:48 | [Watch](Maths-for-AI-ML-II/ep15-entropy-cross-entropy-and-kl-divergence.mp4) | [srt](Maths-for-AI-ML-II/subtitles/ep15-entropy-cross-entropy-and-kl-divergence.srt) |

## Go from Zero

**Advanced Programming with GO** · folder [`Go/`](Go/)

Twenty episodes: Go basics, structs and interfaces, errors, five episodes of concurrency and web servers, Redis, testing and profiling, then heaps and graphs written in Go.

| # | Episode | Length | Video | Subtitles |
|---|---|---|---|---|
| 1 | Go from zero: syntax, the type system, variables and zero values | ~13 min | coming soon |  |
| 2 | Control flow and functions: if, switch, one loop, and multiple returns | ~13 min | coming soon |  |
| 3 | Pointers, slices and maps: how Go uses memory | ~14 min | coming soon |  |
| 4 | Structs, methods and composition over inheritance | ~14 min | coming soon |  |
| 5 | Interfaces, polymorphism and dependency injection | ~15 min | coming soon |  |
| 6 | Packages and modules: visibility rules and go.mod | ~12 min | coming soon |  |
| 7 | Errors in Go: idiomatic handling, wrapping, custom errors, panic and recover | ~13 min | coming soon |  |
| 8 | Goroutines, channels and select | ~15 min | coming soon |  |
| 9 | Mutex, RWMutex, WaitGroup and atomic: thread safety in Go | ~14 min | coming soon |  |
| 10 | Context, worker pools, fan-in/fan-out and pipelines | ~15 min | coming soon |  |
| 11 | HTTP servers in Go: net/http, routing and middleware | ~14 min | coming soon |  |
| 12 | REST APIs in Go: CRUD, validation, auth and responses | ~15 min | coming soon |  |
| 13 | Redis in Go: caching patterns and rate limiting | ~13 min | coming soon |  |
| 14 | Testing and benchmarking in Go: unit tests, table-driven tests and TDD | ~13 min | coming soon |  |
| 15 | Profiling Go: CPU, memory and finding bottlenecks | ~13 min | coming soon |  |
| 16 | Heaps from zero: min-heap, max-heap, heapify, insert and delete | ~15 min | coming soon |  |
| 17 | Heap problems: heap sort, priority queues, top-K, K closest and running median | ~15 min | coming soon |  |
| 18 | Graphs, DFS and BFS: representation, traversal, components and cycles | ~15 min | coming soon |  |
| 19 | Shortest paths: Dijkstra, Bellman-Ford, Floyd-Warshall and 0-1 BFS | ~15 min | coming soon |  |
| 20 | Graph patterns: topological sort, islands, bipartite check and clone graph | ~15 min | coming soon |  |

## Build with GenAI from Zero

**Introduction to AI Applications & GenAI Systems** · folder [`AI-Applications-and-GenAI/`](AI-Applications-and-GenAI/)

Thirteen episodes from 'what even is AI' to working RAG apps, multi-agent systems and voice agents. Light on maths, heavy on building: most episodes end with something you can run.

| # | Episode | Length | Video | Subtitles |
|---|---|---|---|---|
| 1 | AI from zero: rules, machine learning, deep learning and GenAI | 8:10 | [Watch](AI-Applications-and-GenAI/ep01-ai-from-zero.mp4) | [srt](AI-Applications-and-GenAI/subtitles/ep01-ai-from-zero.srt) |
| 2 | The AI toolbox: chat assistants, code assistants, media and productivity tools | 8:01 | [Watch](AI-Applications-and-GenAI/ep02-the-ai-toolbox.mp4) | [srt](AI-Applications-and-GenAI/subtitles/ep02-the-ai-toolbox.srt) |
| 3 | How LLMs work: tokens, next-word prediction, temperature and limits | 8:16 | [Watch](AI-Applications-and-GenAI/ep03-how-llms-work.mp4) | [srt](AI-Applications-and-GenAI/subtitles/ep03-how-llms-work.srt) |
| 4 | Calling LLMs from code: the OpenAI and Anthropic APIs | 9:16 | [Watch](AI-Applications-and-GenAI/ep04-calling-llms-from-code.mp4) | [srt](AI-Applications-and-GenAI/subtitles/ep04-calling-llms-from-code.srt) |
| 5 | Embeddings: turning words and sentences into numbers | ~12 min | coming soon |  |
| 6 | Prompt engineering basics: few-shot, chain of thought, personas and JSON | ~15 min | coming soon |  |
| 7 | Advanced prompting: ReAct, prompt chains and how prompts fail | ~14 min | coming soon |  |
| 8 | RAG from zero: chunk, embed, store, retrieve, with LangChain and ChromaDB | ~15 min | coming soon |  |
| 9 | AI workflows: LangChain chains and no-code automation with n8n, Zapier and Make | 5:49 | [Watch](AI-Applications-and-GenAI/ep09-ai-workflows.mp4) | [srt](AI-Applications-and-GenAI/subtitles/ep09-ai-workflows.srt) |
| 10 | Building AI apps: Streamlit, a chatbot with memory and an end-to-end prototype | ~15 min | coming soon |  |
| 11 | Multi-agent systems: harnesses, autonomy and design patterns | ~14 min | coming soon |  |
| 12 | Voice agents: speech-to-text, text-to-speech and realtime APIs | ~13 min | coming soon |  |
| 13 | AI ethics: bias, misinformation, copyright, privacy and checking AI output | ~12 min | coming soon |  |

## Folder layout

```
sem3/
├── Data-Science/               Data Science from Zero
│   ├── README.md
│   ├── epNN-<topic>.mp4
│   └── subtitles/epNN-<topic>.srt
├── Full-Stack/                 Full Stack from Zero
│   ├── README.md
│   ├── epNN-<topic>.mp4
│   └── subtitles/epNN-<topic>.srt
├── Maths-for-AI-ML-II/         ML Maths from Zero
│   ├── README.md
│   ├── epNN-<topic>.mp4
│   └── subtitles/epNN-<topic>.srt
├── Go/                         Go from Zero
│   ├── README.md
│   ├── epNN-<topic>.mp4
│   └── subtitles/epNN-<topic>.srt
└── AI-Applications-and-GenAI/  Build with GenAI from Zero
    ├── README.md
    ├── epNN-<topic>.mp4
    └── subtitles/epNN-<topic>.srt
```

Each episode is a 1080p `.mp4`. New episodes land here as soon as they're rendered.
