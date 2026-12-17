# Build and learn: AI engineering experiments

Small, runnable experiments with explanations and hands-on exercises. Lessons are scheduled every two days. We discuss concepts first and publish an experiment after the learner is ready.

| Experiment | What you learn |
| --- | --- |
| [001: Document search](experiments/001-document-search/README.md) | Tokenization, word counts, cosine similarity and retrieval |
| [002: Answer from evidence](experiments/002-evidence-shopping/README.md) | Product identity, source attribution, missing evidence and evaluation |

Start with experiment 001. Each folder contains its own setup instructions, code and learning exercise.

## Architecture and flow

### Architecture diagram

The two experiments are separate Python scripts with no shared code. This shows what each one is made of and how input moves through it to printed output.

```mermaid
flowchart TB
    subgraph Inputs["Inputs, command line"]
        direction LR
        QIN["Query words<br/>search.py argument"]
        PIN["Product code and --topic<br/>assistant.py arguments"]
    end

    subgraph Entry["Entry points and checks"]
        direction LR
        CHK["check.py<br/>10 assert checks"]
        MAIN1["main<br/>search.py"]
        MAIN2["main<br/>assistant.py"]
        TST["test_assistant.py<br/>7 unittest tests"]
    end

    subgraph E1["Experiment 001 logic, search.py"]
        SRCH["search<br/>sort, keep score above 0, top 3"]
        SIM["similarity<br/>word counts, cosine score"]
        TOK["tokenize<br/>lowercase, split into words"]
    end

    subgraph E2["Experiment 002 logic, assistant.py"]
        ANS["answer<br/>label each source and cite its id"]
        RET["retrieve<br/>exact product and topic match"]
        ALT["alternatives<br/>other reviewed products, kept separate"]
    end

    subgraph Data["Built-in data"]
        direction LR
        DOCS[("DOCUMENTS<br/>4 short notes")]
        EVID[("EVIDENCE<br/>4 records: id, product,<br/>kind, topic, text")]
    end

    subgraph Out["Printed output"]
        direction LR
        OUT1["score and note<br/>for each match"]
        OUT2["answer with labelled sources,<br/>alternatives if any"]
    end

    QIN --> MAIN1
    PIN --> MAIN2
    MAIN1 --> SRCH
    MAIN2 --> ANS
    CHK -.-> SRCH
    TST -.-> ANS
    SRCH --> SIM
    SIM --> TOK
    ANS --> RET
    ANS --> ALT
    SRCH -- "reads" --> DOCS
    RET -- "reads" --> EVID
    ALT -- "reads" --> EVID
    SRCH -- "ranked matches" --> OUT1
    ANS -- "answer dict" --> OUT2
    DOCS ~~~ OUT1
    EVID ~~~ OUT2
```

Each script's `main` reads the command line and prints what the logic returns. In experiment 001, `search` scores every built-in note against the query with `similarity`, which uses `tokenize` to turn both texts into word counts and compares them with cosine similarity. In experiment 002, `answer` asks `retrieve` for records whose product code and topic match exactly, labels each one as a manufacturer claim or a customer report with its source id, and builds a separate list of other reviewed products from the same records. The dotted arrows are the local checks, which call the functions directly: `check.py` for search and `test_assistant.py` for the evidence rules. Neither script calls a language model or a network service.

### Step-by-step flow

This follows one run of either script from the command to the printed result.

```mermaid
flowchart TD
    START(["Start: run a script"]) --> WHICH{"Which script?"}
    WHICH -- "search.py" --> T1["Tokenize the query and each note<br/>into word counts"]
    T1 --> S1["Score each note with cosine similarity"]
    S1 --> POS{"Any score above 0?"}
    POS -- "no" --> NOM(["End: print 'No matching words found'"])
    POS -- "yes" --> TOP["Sort by score and keep the top 3"]
    TOP --> P1(["End: print score and note for each"])
    WHICH -- "assistant.py" --> R2["Keep records with the exact product code<br/>and topic"]
    R2 --> HAS{"Any matching sources?"}
    HAS -- "no" --> NE["Answer: not enough evidence<br/>about this topic"]
    HAS -- "yes" --> LBL["Label each source as a manufacturer claim<br/>or a customer report, with its id"]
    LBL --> ONLY{"All sources are<br/>manufacturer claims?"}
    ONLY -- "no" --> NOALT["No alternatives listed"]
    ONLY -- "yes" --> LIST["List other products with reviews<br/>on the same topic"]
    NE --> LIST
    NOALT --> P2(["End: print the answer and any alternatives"])
    LIST --> P2
```

Search stops early when no note shares a word with the query, and otherwise prints at most three results. The evidence assistant never uses a record for a different product: if nothing matches, it says it does not have enough evidence instead of guessing. Other products are listed only when the requested product has no customer report, and they are shown as separate products, not as answers for the requested one.

## Projects built from these lessons

Each project now lives in its own repository.

| Project | What it is |
| --- | --- |
| [Customer support AI](https://github.com/Adharsha07/customer-support-ai) | Local web interface and Python API with version-aware policy retrieval, citations, customer accounts, order lookup, tickets and held-out evaluation |
| [Sentinel fraud intelligence](https://github.com/Adharsha07/sentinel-fraud-intelligence) ([live demo](https://adharsha07.github.io/sentinel-fraud-intelligence/)) | Investigator workbench with explainable risk signals, policy evidence retrieval and cited investigation drafts |
| [Evidence shopping assistant](https://github.com/Adharsha07/evidence-shopping-assistant) ([live demo](https://adharsha07.github.io/evidence-shopping-assistant/)) | Browser assistant that answers only from evidence: product filtering, conflicting reviews and missing evidence. It grew out of experiment 002 |
