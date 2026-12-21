# 08 · AI, Analytics, Application Integration and Developer Tools

AI/ML services, the data analytics pipeline, decoupled architectures, CI/CD, end-user computing, and frontend and mobile services.

## 1. AI and machine learning

- **Traditional programming:** you write the rules (if-else). **Machine learning:** you give **examples** and the computer finds the rules.
- **Training** produces a **model**. Asking the model about new data is **inference** (prediction).
- **AI** is the bigger umbrella: any system doing what only humans used to do.

### AWS AI in 3 layers (like a 3-floor building)

| Layer | What | ML skill needed |
| --- | --- | --- |
| **Top: AI services** | Pre-trained models you call through an API | **None**. You use AI, you don't build it |
| **Middle: SageMaker** | Build, train and deploy **your own** model | Data scientists |
| **Bottom: raw compute** | **EC2 with GPUs**, full control | Experts only |

### Ready-to-use AI services (know these for the exam)

| Service | What it does |
| --- | --- |
| **Rekognition** | "The eyes": images and video. Faces, objects, text in images (plate numbers), **face comparison** |
| **Lex** | "The mouth and ears": **chatbots and voicebots** (same tech as Alexa); understands intent |
| **Transcribe** | Speech → text |
| **Polly** | Text → natural speech |
| **Translate** | Language translation |
| **Textract** | Extracts text, **form fields and tables** from documents |
| **Comprehend** | Understands text: **sentiment** (positive or negative), topics |
| **Bedrock** | **Generative AI**: use foundation models from different providers via API; no need to build your own big model |

- **SageMaker = Build → Train → Deploy.** Use it only when no ready-made service fits, because it needs clean data and experts. Example: predicting loan defaults from your own history.
- Rule of thumb: **try the top layer first**. A Rekognition call costs cents and takes an afternoon; building your own face model takes months.

**Example: lending app KYC.** ID uploaded to **S3** → **Textract** reads the fields → **Rekognition** compares the selfie to the ID photo (low score goes to a human) → **Lex** answers "where is my application?" → **SageMaker** only for the default-risk model. Only 1 of 4 parts was custom.

## 2. Data analytics

An AI model is only as good as its data. Analytics turns messy, scattered data into answers.

### The 5-step pipeline (like cooking: shop → fridge → chop → cook → serve)

| Step | Service | What it does |
| --- | --- | --- |
| **Collect** | **Kinesis** | **Real-time streaming** data: clicks, sensors, logs, thousands of events per second. **Data Firehose** delivers a stream straight to S3 or Redshift with no code |
| **Store** | **S3** | **Data lake**: one big bucket holding all the raw data |
| **Prepare** | **Glue** | **Serverless ETL** (Extract, Transform, Load): cleans formats and removes duplicates. **Glue Crawler** scans files and builds the **Data Catalog** (tables, columns, types) |
| **Analyze** | **Athena** / **Redshift** | Athena: **SQL directly on S3**, serverless, **pay per data scanned**. Redshift: **data warehouse** for heavy, frequent reporting on structured data |
| **Visualize** | **QuickSight** | **BI dashboards**: drag and drop, shareable, pay per user or session |

- **Batch vs streaming:** batch = like laundry day, collected and processed later (e.g. nightly; cheap but delayed). Streaming = like an open faucet, real-time → **Kinesis**. Use it for fraud detection, live tracking, sensor alerts.
- **Athena vs Redshift:** occasional queries, nothing to manage → **Athena**. Daily heavy reports by many users on huge structured data → **Redshift**.
- **Tip:** store files in **Parquet** (columnar) so Athena scans less, which makes queries cheaper and faster.
- **Data lake vs data warehouse:** a lake is raw and messy (S3); a warehouse is structured and organized (Redshift).

**Example: food delivery startup.** Order events → **Kinesis** → **S3** → **Glue** cleans and catalogs → **Athena** query ("best branch on weekends?") → **QuickSight** dashboard for the CEO → decision to open the next branch in Ortigas. The same clean data feeds a **SageMaker** forecast. Analytics is the foundation of AI.

**Career tip:** this pipeline is a **data engineer's** job, which is in high demand in the Philippines. Learn SQL, then build a small S3 + Glue + Athena project with any CSV.

## 3. Application integration

- **Tight coupling:** the order service calls the email service directly. If email goes down, orders get stuck too. Like waiting for a friend before you can go home.
- **Decoupling:** put a middleman in between. The order service just leaves a message (like a note in a mailbox) and moves on. One part can fail, restart or scale **without dragging the others down**. This is also what makes Auto Scaling actually work.

| Service | Analogy | Model | Key points |
| --- | --- | --- | --- |
| **SQS** (Simple Queue Service) | A line at the cashier / order slips in the kitchen | **One-to-one, pull-based** | Producer puts messages in; worker pulls when ready. Messages **wait and aren't lost** if the worker is busy or crashes. **Standard** queue = huge scale, order not guaranteed. **FIFO** = strict order, processed once (bank transactions). **Dead-letter queue (DLQ)** holds messages that keep failing, for investigation |
| **SNS** (Simple Notification Service) | Group chat announcement / megaphone | **One-to-many, push-based (pub/sub)** | One message goes to all subscribers at once: Lambda, email, SMS, SQS queues |
| **EventBridge** | Security guard who reads your ID first | **Event bus and router** | **Content-based filtering** with rules (e.g. only big orders → fraud system). Receives events from your apps, **AWS services** and **third-party SaaS apps** |
| **Step Functions** | Conductor of an orchestra / recipe with a checklist | **Orchestration** | Multi-step workflows where **order and state** matter, with failure handling |

- **SQS vs SNS (interview favourite):** a queue vs a megaphone.
- **Why decouple:** **reliability** (one failure doesn't break everything), **scalability** (add workers only where it's slow), **extensibility** (add new features by subscribing to existing events, without touching old code).

**Example: e-commerce checkout.** One "place order" event → **SQS** queues payment processing (the customer sees the thank-you page right away; add workers during sales) → **SNS** sends email, SMS and a warehouse alert at the same time → **EventBridge** routes suspicious orders to the fraud system. If the SMS provider is down, everything else continues, and the failed message waits in the DLQ. Adding loyalty points later is just a new subscriber.

## 4. Developer tools, end-user computing, frontend and mobile

### Developer tools (CI/CD)

Manual uploads are risky (drag and drop, restart, and pray). A **pipeline** works like a factory conveyor belt: **Source → Build → Test → Deploy**.

- **CI (continuous integration):** new code is merged and tested right away. **CD (continuous deployment):** code that passes the tests goes to users automatically.

| Service | Role |
| --- | --- |
| **CodeCommit** | Source: Git repo inside AWS (GitHub is also common) |
| **CodeBuild** | Compiles, packages and **runs tests**. Stops the bug before users see it |
| **CodeDeploy** | Deploys to servers gradually (no downtime), with **rollback** |
| **CodePipeline** | Orchestrates the whole flow, the conductor |
| **CodeArtifact** | Private storage for libraries and packages |
| **CloudFormation** | **Infrastructure as Code (IaC)**: a template file builds the whole environment, repeatably (same for test and prod) |
| **CDK** | IaC written in real languages (Python, TypeScript) |
| **Elastic Beanstalk** | Upload your code; AWS handles servers, load balancing and scaling. Like a rice cooker |

- Why it matters: **no human error**, and no more "it works on my laptop."

### End-user computing

- **Amazon WorkSpaces:** a full **desktop in the cloud** (DaaS). Any device becomes a screen and keyboard.
- **AppStream 2.0:** streams **one application**, not a full desktop. Like Netflix, but you are watching an app.
- Use cases: BPOs using thin clients instead of 500 PCs; a lost WFH laptop holds no customer data; contractors can see data but can't take it home.

### Frontend and mobile

| Service | Role |
| --- | --- |
| **Amplify** | Toolkit for frontend and mobile devs: auth, API, storage, **web hosting**, in a few commands |
| **Cognito** | **Sign-up and sign-in for your app's users**: forgot password, email verification, Google/Facebook login |
| **API Gateway** | The receptionist: receives app requests and routes them to the backend |
| **Lambda** | Serverless backend code |
| **Device Farm** | Test your app on **real phones** of many brands, sizes and OS versions |

- **IAM vs Cognito (common trap):** IAM is for **your team** accessing AWS. Cognito is for **your app's customers**.
- **Serverless web app pattern:** app → **Cognito** (login) → **API Gateway** → **Lambda** → database.

**Example: a 4-person startup delivery app.** Amplify for a quick backend, Cognito for customer sign-ups, API Gateway + Lambda for orders, and CodePipeline turning git push into production in about 8 minutes. The contractor in Cebu works inside WorkSpaces, so no files end up on a personal laptop. One click turns it off when the contract ends.
