<p align="center">
  <img src="assets/hero-banner.svg" width="100%" alt="AI and ML from zero, explained on a chalkboard">
</p>

# AI-ML-CSE

Short video lessons for the B.Tech CSE AI/ML course, drawn on a chalkboard and voiced in plain English. One idea per video, explained from zero, with no fluff. Every video has an English subtitle file.

## Contents

- [Semester 3](#semester-3)
  - [Data Science from Zero](#data-science-from-zero): Fundamentals of Data Science · 24 of 24 ready
  - [Full Stack from Zero](#full-stack-from-zero): Full Stack Web Development · 22 of 22 ready
  - [ML Maths from Zero](#ml-maths-from-zero): Mathematics for AI/ML - II · 15 of 15 ready
  - [Go from Zero](#go-from-zero): Advanced Programming with GO · 0 of 20 ready
  - [Build with GenAI from Zero](#build-with-genai-from-zero): Introduction to AI Applications & GenAI Systems · 13 of 13 ready
- [Download everything at once](#download-everything-at-once)
- [How to watch](#how-to-watch)
- [Folder layout](#folder-layout)

## Download everything at once

One command downloads every episode into a tidy folder, with one subfolder per subject, and puts the English subtitles inside each video. Run the same command again later and it only downloads the episodes you don't have yet. Everything takes about 3.6 GB of space right now.

### Windows

1. Press the **Windows key**, type `PowerShell` and open **Windows PowerShell**.
2. Copy the line below, paste it into the blue window (**Ctrl+V** or right-click) and press **Enter**:

   ```powershell
   irm https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.ps1 | iex
   ```

3. Leave the window open until it says **Done**. Your videos are in your **Videos** folder, inside **AI-ML-CSE**.

To save them somewhere else, for example your D: drive, use this line instead and change the folder inside the quotes:

```powershell
$env:CSE_VIDEOS_DIR = "D:\AI-ML-CSE"; irm https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.ps1 | iex
```

### Mac

1. Press **Cmd+Space**, type `Terminal` and press **Enter**.
2. Copy the line below, paste it in (**Cmd+V**) and press **Enter**:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.sh | bash
   ```

3. Leave Terminal open until it says **Done**. Your videos are in your **Movies** folder, inside **AI-ML-CSE**.

To save them somewhere else, put the folder in quotes at the end, like this:

```bash
curl -fsSL https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.sh | bash -s -- "$HOME/Desktop/AI-ML-CSE"
```

### Linux

Open a terminal and run the same line as on a Mac. Your videos go to `~/Videos/AI-ML-CSE`, and you can pick another folder the same way.

### Subtitles need ffmpeg

ffmpeg is a free tool that puts the subtitles inside each video. If you don't have it, the command tells you and still downloads everything, with each subtitle saved as a `.srt` file next to its video (VLC picks those up by itself). To get it:

- **Windows:** run `winget install --id Gyan.FFmpeg -e` in PowerShell, then close PowerShell and open it again.
- **Mac:** run `brew install ffmpeg` in Terminal. If it says `brew` isn't found, install Homebrew first from [brew.sh](https://brew.sh).
- **Linux:** run `sudo apt install ffmpeg` (Ubuntu or Debian) or `sudo dnf install ffmpeg` (Fedora).

Once ffmpeg is in, run the download command again. It moves the subtitles inside the videos you already have, without downloading them again.

### Getting new episodes later

Run the exact same command again whenever you like. It checks what's already in your folder, downloads only the new episodes (plus any that were re-uploaded with a fix) and leaves everything else alone. If you picked your own folder the first time, use the same folder again.

If the download stops halfway, because the internet dropped or you closed the window, just run it again. Half-finished files are thrown away and redone, and finished ones are kept.

### Turning on subtitles

- **VLC (any computer):** while the video plays, open **Subtitle > Sub Track** and choose **English**.
- **VLC on a phone:** tap the speech bubble icon and choose **English**.
- **Windows Media Player:** click the **CC** button at the bottom.
- **QuickTime on a Mac:** open **View > Subtitles** and choose **English**.

### Good to know

- Your folder ends up like this:

  ```
  AI-ML-CSE/
  └── Semester 3/
      ├── AI Applications and GenAI/
      │   ├── ep01-ai-from-zero.mp4
      │   └── ... (13 episodes)
      ├── Data Science/
      │   ├── ep01-what-data-science-really-is.mp4
      │   └── ... (24 episodes)
      ├── Full Stack/
      │   ├── ep01-react-catch-up-from-zero.mp4
      │   └── ... (22 episodes)
      └── Maths for AI ML II/
          ├── ep01-distributions-in-real-data.mp4
          └── ... (15 episodes)
  ```

- To download one subject only, set `CSE_ONLY` first. On Windows: `$env:CSE_ONLY = "Data-Science"; irm https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.ps1 | iex`. On Mac or Linux: `curl -fsSL https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.sh | CSE_ONLY=Data-Science bash`.
- If it says GitHub's **rate limit** is used up, GitHub only allows 60 checks an hour from one internet connection (a busy college Wi-Fi can use that up). Wait a while and run it again.
- The command only downloads from this repo and only writes inside the folder it shows you. You can read exactly what it does in [`tools/download.ps1`](tools/download.ps1) and [`tools/download.sh`](tools/download.sh).

## How to watch

1. Click a file name in the **Video file** column.
2. Press **View raw** or the download button. GitHub often won't play big videos in the page.
3. Click **srt** for the subtitles, download it and add it in your player (in VLC: **Subtitle > Add Subtitle File**).

## Semester 3

94 episodes planned across five subjects, 74 ready. The same tables are in [`sem3/`](sem3/) and in each subject's folder.

| Subject | Series | Folder | Episodes | Ready | Running time |
|---|---|---|:-:|:-:|:-:|
| Fundamentals of Data Science | [Data Science from Zero](#data-science-from-zero) | [`sem3/Data-Science/`](sem3/Data-Science/) | 24 | 24 | 4 h 57 min |
| Full Stack Web Development | [Full Stack from Zero](#full-stack-from-zero) | [`sem3/Full-Stack/`](sem3/Full-Stack/) | 22 | 22 | 4 h 10 min |
| Mathematics for AI/ML - II | [ML Maths from Zero](#ml-maths-from-zero) | [`sem3/Maths-for-AI-ML-II/`](sem3/Maths-for-AI-ML-II/) | 15 | 15 | 1 h 56 min |
| Advanced Programming with GO | [Go from Zero](#go-from-zero) | [`sem3/Go/`](sem3/Go/) | 20 | 0 | – |
| Introduction to AI Applications & GenAI Systems | [Build with GenAI from Zero](#build-with-genai-from-zero) | [`sem3/AI-Applications-and-GenAI/`](sem3/AI-Applications-and-GenAI/) | 13 | 13 | 1 h 29 min |

### [Data Science from Zero](sem3/Data-Science/)

**Fundamentals of Data Science** · 24 of 24 ready · 4 h 57 min in all

| # | Episode | Length | Video file | Subtitles |
|:-:|---|:-:|---|:-:|
| 01 | What data science really is: the lifecycle and the kinds of ML problems | 11:56 | [`ep01-what-data-science-really-is.mp4`](sem3/Data-Science/ep01-what-data-science-really-is.mp4) | [srt](sem3/Data-Science/subtitles/ep01-what-data-science-really-is.srt) |
| 02 | Simple linear regression: fitting the best straight line | 11:42 | [`ep02-simple-linear-regression.mp4`](sem3/Data-Science/ep02-simple-linear-regression.mp4) | [srt](sem3/Data-Science/subtitles/ep02-simple-linear-regression.srt) |
| 03 | Multiple linear regression and how to grade it: R², RMSE, MAE and residuals | 12:27 | [`ep03-multiple-linear-regression.mp4`](sem3/Data-Science/ep03-multiple-linear-regression.mp4) | [srt](sem3/Data-Science/subtitles/ep03-multiple-linear-regression.srt) |
| 04 | Overfitting, bias-variance and regularisation: Ridge, Lasso and ElasticNet | 12:37 | [`ep04-overfitting-bias-variance-and-regularisation.mp4`](sem3/Data-Science/ep04-overfitting-bias-variance-and-regularisation.mp4) | [srt](sem3/Data-Science/subtitles/ep04-overfitting-bias-variance-and-regularisation.srt) |
| 05 | Logistic regression and imbalanced data: sigmoid, boundaries and SMOTE | 13:10 | [`ep05-logistic-regression-and-imbalanced-data.mp4`](sem3/Data-Science/ep05-logistic-regression-and-imbalanced-data.mp4) | [srt](sem3/Data-Science/subtitles/ep05-logistic-regression-and-imbalanced-data.srt) |
| 06 | Grading a classifier: accuracy, precision, recall, F1 and ROC-AUC | 12:22 | [`ep06-grading-a-classifier.mp4`](sem3/Data-Science/ep06-grading-a-classifier.mp4) | [srt](sem3/Data-Science/subtitles/ep06-grading-a-classifier.srt) |
| 07 | Distance and K-Nearest Neighbours: Euclidean, Manhattan and cosine | 12:04 | [`ep07-distance-and-k-nearest-neighbours.mp4`](sem3/Data-Science/ep07-distance-and-k-nearest-neighbours.mp4) | [srt](sem3/Data-Science/subtitles/ep07-distance-and-k-nearest-neighbours.srt) |
| 08 | Decision trees and regression trees: Gini, entropy, depth and pruning | 12:09 | [`ep08-decision-trees-and-regression-trees.mp4`](sem3/Data-Science/ep08-decision-trees-and-regression-trees.mp4) | [srt](sem3/Data-Science/subtitles/ep08-decision-trees-and-regression-trees.srt) |
| 09 | Support vector machines: margins and the kernel trick | 12:18 | [`ep09-support-vector-machines.mp4`](sem3/Data-Science/ep09-support-vector-machines.mp4) | [srt](sem3/Data-Science/subtitles/ep09-support-vector-machines.srt) |
| 10 | Naive Bayes: Gaussian, Multinomial and Bernoulli | 12:49 | [`ep10-naive-bayes.mp4`](sem3/Data-Science/ep10-naive-bayes.mp4) | [srt](sem3/Data-Science/subtitles/ep10-naive-bayes.srt) |
| 11 | Bagging and random forests: the wisdom of crowds | 12:18 | [`ep11-bagging-and-random-forests.mp4`](sem3/Data-Science/ep11-bagging-and-random-forests.mp4) | [srt](sem3/Data-Science/subtitles/ep11-bagging-and-random-forests.srt) |
| 12 | Boosting: AdaBoost and gradient boosting | 12:20 | [`ep12-boosting.mp4`](sem3/Data-Science/ep12-boosting.mp4) | [srt](sem3/Data-Science/subtitles/ep12-boosting.srt) |
| 13 | XGBoost and LightGBM: boosting for real-world data | 12:41 | [`ep13-xgboost-and-lightgbm.mp4`](sem3/Data-Science/ep13-xgboost-and-lightgbm.mp4) | [srt](sem3/Data-Science/subtitles/ep13-xgboost-and-lightgbm.srt) |
| 14 | Voting, stacking and blending: combining different models | 12:07 | [`ep14-voting-stacking-and-blending.mp4`](sem3/Data-Science/ep14-voting-stacking-and-blending.mp4) | [srt](sem3/Data-Science/subtitles/ep14-voting-stacking-and-blending.srt) |
| 15 | Unsupervised learning and the curse of dimensionality | 12:24 | [`ep15-unsupervised-learning.mp4`](sem3/Data-Science/ep15-unsupervised-learning.mp4) | [srt](sem3/Data-Science/subtitles/ep15-unsupervised-learning.srt) |
| 16 | K-Means: clustering, K-Means++, the elbow and the silhouette | 12:22 | [`ep16-k-means.mp4`](sem3/Data-Science/ep16-k-means.mp4) | [srt](sem3/Data-Science/subtitles/ep16-k-means.srt) |
| 17 | Hierarchical clustering and DBSCAN | 12:24 | [`ep17-hierarchical-clustering-and-dbscan.mp4`](sem3/Data-Science/ep17-hierarchical-clustering-and-dbscan.mp4) | [srt](sem3/Data-Science/subtitles/ep17-hierarchical-clustering-and-dbscan.srt) |
| 18 | Gaussian mixture models and cluster validation | 12:12 | [`ep18-gaussian-mixture-models-and-cluster-validation.mp4`](sem3/Data-Science/ep18-gaussian-mixture-models-and-cluster-validation.mp4) | [srt](sem3/Data-Science/subtitles/ep18-gaussian-mixture-models-and-cluster-validation.srt) |
| 19 | PCA and SVD in practice: scree plots and reconstruction error | 12:07 | [`ep19-pca-and-svd-in-practice.mp4`](sem3/Data-Science/ep19-pca-and-svd-in-practice.mp4) | [srt](sem3/Data-Science/subtitles/ep19-pca-and-svd-in-practice.srt) |
| 20 | t-SNE and UMAP: drawing high-dimensional data | 12:01 | [`ep20-t-sne-and-umap.mp4`](sem3/Data-Science/ep20-t-sne-and-umap.mp4) | [srt](sem3/Data-Science/subtitles/ep20-t-sne-and-umap.srt) |
| 21 | Anomaly detection: z-scores, IQR and Isolation Forest | 12:06 | [`ep21-anomaly-detection.mp4`](sem3/Data-Science/ep21-anomaly-detection.mp4) | [srt](sem3/Data-Science/subtitles/ep21-anomaly-detection.srt) |
| 22 | Association rules: market baskets, Apriori and FP-Growth | 12:24 | [`ep22-association-rules.mp4`](sem3/Data-Science/ep22-association-rules.mp4) | [srt](sem3/Data-Science/subtitles/ep22-association-rules.srt) |
| 23 | Hyperparameter tuning: grid search, random search and Optuna | 12:01 | [`ep23-hyperparameter-tuning.mp4`](sem3/Data-Science/ep23-hyperparameter-tuning.mp4) | [srt](sem3/Data-Science/subtitles/ep23-hyperparameter-tuning.srt) |
| 24 | Two mini projects: customer segmentation and document clustering | 13:55 | [`ep24-two-mini-projects.mp4`](sem3/Data-Science/ep24-two-mini-projects.mp4) | [srt](sem3/Data-Science/subtitles/ep24-two-mini-projects.srt) |

[Back to contents](#contents)

### [Full Stack from Zero](sem3/Full-Stack/)

**Full Stack Web Development** · 22 of 22 ready · 4 h 10 min in all

| # | Episode | Length | Video file | Subtitles |
|:-:|---|:-:|---|:-:|
| 01 | React catch-up from zero: components, useState, useEffect, useRef and Context | 12:04 | [`ep01-react-catch-up-from-zero.mp4`](sem3/Full-Stack/ep01-react-catch-up-from-zero.mp4) | [srt](sem3/Full-Stack/subtitles/ep01-react-catch-up-from-zero.srt) |
| 02 | Backend catch-up: Express middleware, Mongoose CRUD and JWT tokens | 12:08 | [`ep02-backend-catch-up.mp4`](sem3/Full-Stack/ep02-backend-catch-up.mp4) | [srt](sem3/Full-Stack/subtitles/ep02-backend-catch-up.srt) |
| 03 | Redux Toolkit: store, slices, Provider, useSelector, useDispatch and DevTools | 11:54 | [`ep03-redux-toolkit.mp4`](sem3/Full-Stack/ep03-redux-toolkit.mp4) | [srt](sem3/Full-Stack/subtitles/ep03-redux-toolkit.srt) |
| 04 | Async Redux: createAsyncThunk and RTK Query | 11:51 | [`ep04-async-redux.mp4`](sem3/Full-Stack/ep04-async-redux.mp4) | [srt](sem3/Full-Stack/subtitles/ep04-async-redux.srt) |
| 05 | Advanced React hooks: useCallback, useMemo, useReducer, useTransition, useDeferredValue and useId | 11:30 | [`ep05-advanced-react-hooks.mp4`](sem3/Full-Stack/ep05-advanced-react-hooks.mp4) | [srt](sem3/Full-Stack/subtitles/ep05-advanced-react-hooks.srt) |
| 06 | Code splitting and bundle size: React.lazy, Suspense, import(), tree shaking and Vite | 11:52 | [`ep06-code-splitting-and-bundle-size.mp4`](sem3/Full-Stack/ep06-code-splitting-and-bundle-size.mp4) | [srt](sem3/Full-Stack/subtitles/ep06-code-splitting-and-bundle-size.srt) |
| 07 | Advanced Mongoose: hooks, virtuals, methods, discriminators and transactions | 12:01 | [`ep07-advanced-mongoose.mp4`](sem3/Full-Stack/ep07-advanced-mongoose.mp4) | [srt](sem3/Full-Stack/subtitles/ep07-advanced-mongoose.srt) |
| 08 | MongoDB aggregation pipelines: $match to $facet | 11:25 | [`ep08-mongodb-aggregation-pipelines.mp4`](sem3/Full-Stack/ep08-mongodb-aggregation-pipelines.mp4) | [srt](sem3/Full-Stack/subtitles/ep08-mongodb-aggregation-pipelines.srt) |
| 09 | Data validation: JSON Schema, Mongoose validators and Zod | 11:43 | [`ep09-data-validation.mp4`](sem3/Full-Stack/ep09-data-validation.mp4) | [srt](sem3/Full-Stack/subtitles/ep09-data-validation.srt) |
| 10 | Data modelling and indexing in MongoDB: embed or reference, and explain() | 11:42 | [`ep10-data-modelling-and-indexing-in-mongodb.mp4`](sem3/Full-Stack/ep10-data-modelling-and-indexing-in-mongodb.mp4) | [srt](sem3/Full-Stack/subtitles/ep10-data-modelling-and-indexing-in-mongodb.srt) |
| 11 | Node.js streams, worker threads and the cluster module | 11:24 | [`ep11-node-js-streams-worker-threads.mp4`](sem3/Full-Stack/ep11-node-js-streams-worker-threads.mp4) | [srt](sem3/Full-Stack/subtitles/ep11-node-js-streams-worker-threads.srt) |
| 12 | WebSockets and Socket.IO: rooms, namespaces, broadcasting and auth | 11:19 | [`ep12-websockets-and-socket-io.mp4`](sem3/Full-Stack/ep12-websockets-and-socket-io.mp4) | [srt](sem3/Full-Stack/subtitles/ep12-websockets-and-socket-io.srt) |
| 13 | Server-Sent Events and choosing a protocol: SSE, WebSockets, WebRTC or polling | 11:12 | [`ep13-server-sent-events.mp4`](sem3/Full-Stack/ep13-server-sent-events.mp4) | [srt](sem3/Full-Stack/subtitles/ep13-server-sent-events.srt) |
| 14 | Building real-time features: chat, typing, presence and notifications | 11:31 | [`ep14-building-real-time-features.mp4`](sem3/Full-Stack/ep14-building-real-time-features.mp4) | [srt](sem3/Full-Stack/subtitles/ep14-building-real-time-features.srt) |
| 15 | WebRTC: peer-to-peer video and data, from getUserMedia to TURN | 11:04 | [`ep15-webrtc.mp4`](sem3/Full-Stack/ep15-webrtc.mp4) | [srt](sem3/Full-Stack/subtitles/ep15-webrtc.srt) |
| 16 | Database schema design: ER diagrams, keys, normalisation and query speed | 11:37 | [`ep16-database-schema-design.mp4`](sem3/Full-Stack/ep16-database-schema-design.mp4) | [srt](sem3/Full-Stack/subtitles/ep16-database-schema-design.srt) |
| 17 | What happens when you type a URL: DNS, TCP, TLS, HTTP and reverse proxies | 11:16 | [`ep17-what-happens-when-you-type-a-url.mp4`](sem3/Full-Stack/ep17-what-happens-when-you-type-a-url.mp4) | [srt](sem3/Full-Stack/subtitles/ep17-what-happens-when-you-type-a-url.srt) |
| 18 | Scaling compute: monolith vs distributed, vertical vs horizontal, load balancers and serverless | 10:47 | [`ep18-scaling-compute.mp4`](sem3/Full-Stack/ep18-scaling-compute.mp4) | [srt](sem3/Full-Stack/subtitles/ep18-scaling-compute.srt) |
| 19 | Scaling data: replication, sharding, SQL vs NoSQL and Redis caching | 10:39 | [`ep19-scaling-data.mp4`](sem3/Full-Stack/ep19-scaling-data.mp4) | [srt](sem3/Full-Stack/subtitles/ep19-scaling-data.srt) |
| 20 | From 0 to 1 million users: scaling step by step | 10:35 | [`ep20-from-0-to-1-million-users.mp4`](sem3/Full-Stack/ep20-from-0-to-1-million-users.mp4) | [srt](sem3/Full-Stack/subtitles/ep20-from-0-to-1-million-users.srt) |
| 21 | Queues, CDNs and the edge: async work and architectural trade-offs | 10:24 | [`ep21-queues-cdns-and-the-edge.mp4`](sem3/Full-Stack/ep21-queues-cdns-and-the-edge.mp4) | [srt](sem3/Full-Stack/subtitles/ep21-queues-cdns-and-the-edge.srt) |
| 22 | Distributed systems and the CAP theorem | 10:18 | [`ep22-distributed-systems-and-the-cap-theorem.mp4`](sem3/Full-Stack/ep22-distributed-systems-and-the-cap-theorem.mp4) | [srt](sem3/Full-Stack/subtitles/ep22-distributed-systems-and-the-cap-theorem.srt) |

[Back to contents](#contents)

### [ML Maths from Zero](sem3/Maths-for-AI-ML-II/)

**Mathematics for AI/ML - II** · 15 of 15 ready · 1 h 56 min in all

| # | Episode | Length | Video file | Subtitles |
|:-:|---|:-:|---|:-:|
| 01 | Distributions in real data: normal, binomial and Poisson | 12:30 | [`ep01-distributions-in-real-data.mp4`](sem3/Maths-for-AI-ML-II/ep01-distributions-in-real-data.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep01-distributions-in-real-data.srt) |
| 02 | Sampling, standard error, the CLT and confidence intervals | 10:56 | [`ep02-sampling-standard-error-the-clt.mp4`](sem3/Maths-for-AI-ML-II/ep02-sampling-standard-error-the-clt.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep02-sampling-standard-error-the-clt.srt) |
| 03 | Hypothesis testing from zero: null, p-value, errors and the z-test | 9:49 | [`ep03-hypothesis-testing-from-zero.mp4`](sem3/Maths-for-AI-ML-II/ep03-hypothesis-testing-from-zero.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep03-hypothesis-testing-from-zero.srt) |
| 04 | t-tests: one-sample and two-sample, with worked examples | 7:51 | [`ep04-t-tests.mp4`](sem3/Maths-for-AI-ML-II/ep04-t-tests.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep04-t-tests.srt) |
| 05 | Chi-square and ANOVA: testing categories and many groups | 7:38 | [`ep05-chi-square-and-anova.mp4`](sem3/Maths-for-AI-ML-II/ep05-chi-square-and-anova.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep05-chi-square-and-anova.srt) |
| 06 | Partial derivatives and the gradient: which way is uphill | 6:55 | [`ep06-partial-derivatives-and-the-gradient.mp4`](sem3/Maths-for-AI-ML-II/ep06-partial-derivatives-and-the-gradient.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep06-partial-derivatives-and-the-gradient.srt) |
| 07 | The Jacobian and the Hessian: many outputs and curvature | 6:38 | [`ep07-the-jacobian-and-the-hessian.mp4`](sem3/Maths-for-AI-ML-II/ep07-the-jacobian-and-the-hessian.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep07-the-jacobian-and-the-hessian.srt) |
| 08 | Integration for ML: area, expectations and the Gaussian integral | 6:48 | [`ep08-integration-for-ml.mp4`](sem3/Maths-for-AI-ML-II/ep08-integration-for-ml.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep08-integration-for-ml.srt) |
| 09 | Chain rule and backpropagation: how neural networks learn | 6:33 | [`ep09-chain-rule-and-backpropagation.mp4`](sem3/Maths-for-AI-ML-II/ep09-chain-rule-and-backpropagation.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep09-chain-rule-and-backpropagation.srt) |
| 10 | LU and QR decomposition: breaking matrices into easy parts | 6:09 | [`ep10-lu-and-qr-decomposition.mp4`](sem3/Maths-for-AI-ML-II/ep10-lu-and-qr-decomposition.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep10-lu-and-qr-decomposition.srt) |
| 11 | Eigendecomposition and SVD: the matrix decompositions ML runs on | 7:15 | [`ep11-eigendecomposition-and-svd.mp4`](sem3/Maths-for-AI-ML-II/ep11-eigendecomposition-and-svd.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep11-eigendecomposition-and-svd.srt) |
| 12 | PCA step by step: squeezing data without losing the story | 6:07 | [`ep12-pca-step-by-step.mp4`](sem3/Maths-for-AI-ML-II/ep12-pca-step-by-step.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep12-pca-step-by-step.srt) |
| 13 | Training that works: learning rates, saddle points and exploding gradients | 7:11 | [`ep13-training-that-works.mp4`](sem3/Maths-for-AI-ML-II/ep13-training-that-works.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep13-training-that-works.srt) |
| 14 | Gaussian, Bernoulli, categorical and softmax: probability in model outputs | 6:29 | [`ep14-gaussian-bernoulli-categorical-and-softmax.mp4`](sem3/Maths-for-AI-ML-II/ep14-gaussian-bernoulli-categorical-and-softmax.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep14-gaussian-bernoulli-categorical-and-softmax.srt) |
| 15 | Entropy, cross-entropy and KL divergence: the losses behind deep learning | 6:48 | [`ep15-entropy-cross-entropy-and-kl-divergence.mp4`](sem3/Maths-for-AI-ML-II/ep15-entropy-cross-entropy-and-kl-divergence.mp4) | [srt](sem3/Maths-for-AI-ML-II/subtitles/ep15-entropy-cross-entropy-and-kl-divergence.srt) |

[Back to contents](#contents)

### [Go from Zero](sem3/Go/)

**Advanced Programming with GO** · 0 of 20 ready

| # | Episode | Length | Video file | Subtitles |
|:-:|---|:-:|---|:-:|
| 01 | Go from zero: syntax, the type system, variables and zero values | ~13 min | _coming soon_ | – |
| 02 | Control flow and functions: if, switch, one loop, and multiple returns | ~13 min | _coming soon_ | – |
| 03 | Pointers, slices and maps: how Go uses memory | ~14 min | _coming soon_ | – |
| 04 | Structs, methods and composition over inheritance | ~14 min | _coming soon_ | – |
| 05 | Interfaces, polymorphism and dependency injection | ~15 min | _coming soon_ | – |
| 06 | Packages and modules: visibility rules and go.mod | ~12 min | _coming soon_ | – |
| 07 | Errors in Go: idiomatic handling, wrapping, custom errors, panic and recover | ~13 min | _coming soon_ | – |
| 08 | Goroutines, channels and select | ~15 min | _coming soon_ | – |
| 09 | Mutex, RWMutex, WaitGroup and atomic: thread safety in Go | ~14 min | _coming soon_ | – |
| 10 | Context, worker pools, fan-in/fan-out and pipelines | ~15 min | _coming soon_ | – |
| 11 | HTTP servers in Go: net/http, routing and middleware | ~14 min | _coming soon_ | – |
| 12 | REST APIs in Go: CRUD, validation, auth and responses | ~15 min | _coming soon_ | – |
| 13 | Redis in Go: caching patterns and rate limiting | ~13 min | _coming soon_ | – |
| 14 | Testing and benchmarking in Go: unit tests, table-driven tests and TDD | ~13 min | _coming soon_ | – |
| 15 | Profiling Go: CPU, memory and finding bottlenecks | ~13 min | _coming soon_ | – |
| 16 | Heaps from zero: min-heap, max-heap, heapify, insert and delete | ~15 min | _coming soon_ | – |
| 17 | Heap problems: heap sort, priority queues, top-K, K closest and running median | ~15 min | _coming soon_ | – |
| 18 | Graphs, DFS and BFS: representation, traversal, components and cycles | ~15 min | _coming soon_ | – |
| 19 | Shortest paths: Dijkstra, Bellman-Ford, Floyd-Warshall and 0-1 BFS | ~15 min | _coming soon_ | – |
| 20 | Graph patterns: topological sort, islands, bipartite check and clone graph | ~15 min | _coming soon_ | – |

[Back to contents](#contents)

### [Build with GenAI from Zero](sem3/AI-Applications-and-GenAI/)

**Introduction to AI Applications & GenAI Systems** · 13 of 13 ready · 1 h 29 min in all

| # | Episode | Length | Video file | Subtitles |
|:-:|---|:-:|---|:-:|
| 01 | AI from zero: rules, machine learning, deep learning and GenAI | 8:10 | [`ep01-ai-from-zero.mp4`](sem3/AI-Applications-and-GenAI/ep01-ai-from-zero.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep01-ai-from-zero.srt) |
| 02 | The AI toolbox: chat assistants, code assistants, media and productivity tools | 8:01 | [`ep02-the-ai-toolbox.mp4`](sem3/AI-Applications-and-GenAI/ep02-the-ai-toolbox.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep02-the-ai-toolbox.srt) |
| 03 | How LLMs work: tokens, next-word prediction, temperature and limits | 8:16 | [`ep03-how-llms-work.mp4`](sem3/AI-Applications-and-GenAI/ep03-how-llms-work.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep03-how-llms-work.srt) |
| 04 | Calling LLMs from code: the OpenAI and Anthropic APIs | 9:16 | [`ep04-calling-llms-from-code.mp4`](sem3/AI-Applications-and-GenAI/ep04-calling-llms-from-code.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep04-calling-llms-from-code.srt) |
| 05 | Embeddings: turning words and sentences into numbers | 7:02 | [`ep05-embeddings.mp4`](sem3/AI-Applications-and-GenAI/ep05-embeddings.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep05-embeddings.srt) |
| 06 | Prompt engineering basics: few-shot, chain of thought, personas and JSON | 6:41 | [`ep06-prompt-engineering-basics.mp4`](sem3/AI-Applications-and-GenAI/ep06-prompt-engineering-basics.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep06-prompt-engineering-basics.srt) |
| 07 | Advanced prompting: ReAct, prompt chains and how prompts fail | 5:45 | [`ep07-advanced-prompting.mp4`](sem3/AI-Applications-and-GenAI/ep07-advanced-prompting.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep07-advanced-prompting.srt) |
| 08 | RAG from zero: chunk, embed, store, retrieve, with LangChain and ChromaDB | 6:43 | [`ep08-rag-from-zero.mp4`](sem3/AI-Applications-and-GenAI/ep08-rag-from-zero.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep08-rag-from-zero.srt) |
| 09 | AI workflows: LangChain chains and no-code automation with n8n, Zapier and Make | 5:49 | [`ep09-ai-workflows.mp4`](sem3/AI-Applications-and-GenAI/ep09-ai-workflows.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep09-ai-workflows.srt) |
| 10 | Building AI apps: Streamlit, a chatbot with memory and an end-to-end prototype | 5:42 | [`ep10-building-ai-apps.mp4`](sem3/AI-Applications-and-GenAI/ep10-building-ai-apps.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep10-building-ai-apps.srt) |
| 11 | Multi-agent systems: harnesses, autonomy and design patterns | 5:50 | [`ep11-multi-agent-systems.mp4`](sem3/AI-Applications-and-GenAI/ep11-multi-agent-systems.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep11-multi-agent-systems.srt) |
| 12 | Voice agents: speech-to-text, text-to-speech and realtime APIs | 5:05 | [`ep12-voice-agents.mp4`](sem3/AI-Applications-and-GenAI/ep12-voice-agents.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep12-voice-agents.srt) |
| 13 | AI ethics: bias, misinformation, copyright, privacy and checking AI output | 6:17 | [`ep13-ai-ethics.mp4`](sem3/AI-Applications-and-GenAI/ep13-ai-ethics.mp4) | [srt](sem3/AI-Applications-and-GenAI/subtitles/ep13-ai-ethics.srt) |

[Back to contents](#contents)

## Folder layout

```
assets/                         banner and images for these pages
sem3/
├── README.md                   episode tables for every subject
├── Data-Science/               Fundamentals of Data Science
├── Full-Stack/                 Full Stack Web Development
├── Maths-for-AI-ML-II/         Mathematics for AI/ML - II
├── Go/                         Advanced Programming with GO
└── AI-Applications-and-GenAI/  Introduction to AI Applications & GenAI Systems
```

Inside each subject, videos sit at the top and subtitles go in a `subtitles/` folder.
