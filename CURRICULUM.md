# 30-day curriculum

Study 3–5 hours per day: concept, example, exercise, tests, interview practice. Examples are snippets, not complete solutions; commands are shell commands where indicated. Ask Codex to teach each lesson and explain prerequisites. All telemetry is synthetic.

## Day 1: Variables and dictionaries

**Concept:** A variable labels a value; a dictionary maps keys to values.

**Example:**
```
device = {'cpu': 85}; print(device['cpu'])
```

**Exercise:** Complete practice/day01.py; count critical devices.

**Mastery check:** 2 critical devices; explain list vs dictionary.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 2: Functions and loops

**Concept:** A function packages reusable logic; a loop repeats it.

**Example:**
```
def healthy(cpu): return cpu < 70
```

**Exercise:** Write classify(cpu) and summarize five devices.

**Mastery check:** Test 69, 70, 89, 90.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 3: Classes

**Concept:** A class is a blueprint; an instance holds its own state.

**Example:**
```
class Device:
    def __init__(self, name): self.name = name
```

**Exercise:** Create Device with name, cpu and health method.

**Mastery check:** Two instances retain separate values.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 4: OOP and composition

**Concept:** Composition gives an object another object to delegate work to.

**Example:**
```
class Router(Device): pass
```

**Exercise:** Create Router and Switch; share a health checker.

**Mastery check:** Explain inheritance versus composition.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 5: Errors and logging

**Concept:** Exceptions signal failures; logs record what happened.

**Example:**
```
try:
    int('bad')
except ValueError:
    print('invalid')
```

**Exercise:** Handle missing CPU and simulated timeout; log device ID.

**Mastery check:** One failed device does not stop the batch.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 6: Generators and decorators

**Concept:** Generators yield values lazily; decorators wrap behavior.

**Example:**
```
def ids():
    for i in range(3): yield i
```

**Exercise:** Generate 10,000 IDs lazily; write a timing decorator.

**Mastery check:** Explain yield versus return.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 7: Concurrency

**Concept:** Threads or asyncio overlap waiting; processes can help CPU-heavy work.

**Example:**
```
from concurrent.futures import ThreadPoolExecutor
```

**Exercise:** Simulate checks with sleep; compare sequential and 5 threads.

**Mastery check:** Measure elapsed time and bound concurrency.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 8: HTTP and JSON

**Concept:** A request asks a server to act; response carries status and data.

**Example:**
```
import json
print(json.dumps({'status':'QUEUED'}))
```

**Exercise:** Design GET /devices and POST /runs request/response examples.

**Mastery check:** Explain 200, 201, 202, 400, 404.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 9: Django setup

**Concept:** Django routes URLs to views.

**Example:**
```
python -m pip install django djangorestframework
```

**Exercise:** Create a virtualenv and Django project; add health endpoint.

**Mastery check:** GET health returns 200.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 10: ORM and database

**Concept:** Models map Python objects to persistent rows.

**Example:**
```
python manage.py makemigrations
python manage.py migrate
```

**Exercise:** Create Device, Run and DeviceCheck models using SQLite initially.

**Mastery check:** Create and query records; explain foreign keys.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 11: REST API

**Concept:** Serializers convert objects and validate input.

**Example:**
```
from rest_framework import serializers
```

**Exercise:** Implement GET devices and POST runs with DRF.

**Mastery check:** Valid request succeeds; invalid CPU returns 400.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 12: API security and tests

**Concept:** Authentication identifies caller; authorization controls access.

**Example:**
```
from rest_framework.test import APITestCase
```

**Exercise:** Add permissions, pagination and API tests.

**Mastery check:** Unauthorized access denied; no secrets in code.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 13: Redis

**Concept:** Redis is a fast key-value store; TTL expires data.

**Example:**
```
SET device:1:status HEALTHY EX 60
```

**Exercise:** Run Redis locally with Docker/WSL; practice GET, SET, TTL; cache status.

**Mastery check:** Cache miss falls back to database.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 14: Celery

**Concept:** A broker holds jobs; workers execute them outside HTTP requests.

**Example:**
```
# task.delay(device_id) queues work
```

**Exercise:** Connect Celery to Redis; POST run returns 202 and ID.

**Mastery check:** Worker updates durable status; retry is idempotent.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 15: Networking basics

**Concept:** IP identifies hosts; DNS resolves names; TCP connects endpoints; SSH provides secure remote access.

**Example:**
```
import ipaddress
print(ipaddress.ip_address('192.0.2.1'))
```

**Exercise:** Explain routers, switches, SD-WAN; build synthetic inventory.

**Mastery check:** Explain latency, packet loss and interface state.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 16: Device checks

**Concept:** A diagnostic reads state without changing it.

**Example:**
```
def check(device): return {'cpu': device['cpu']}
```

**Exercise:** Implement simulator adapter with timeout and failure injection.

**Mastery check:** No live network access; test failures.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 17: Correlation and guardrails

**Concept:** Related alerts can be grouped by device and time window.

**Example:**
```
key = ('router-1', 'high_cpu')
```

**Exercise:** Deduplicate alerts; simulate approved remediation with pre/post checks and rollback.

**Mastery check:** Repeated event does not repeat action.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 18: Telemetry features

**Concept:** Features are numerical inputs to a model.

**Example:**
```
import pandas as pd
```

**Exercise:** Generate synthetic timestamped CPU, latency, loss data; clean missing values.

**Mastery check:** No future leakage; chronological split.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 19: Supervised ML

**Concept:** A classifier learns from labeled examples.

**Example:**
```
from sklearn.ensemble import RandomForestClassifier
```

**Exercise:** Train classifier on synthetic healthy/fault labels.

**Mastery check:** Report precision, recall and confusion matrix on held-out data.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 20: Anomaly detection

**Concept:** Unsupervised models learn unusual patterns without fault labels.

**Example:**
```
from sklearn.ensemble import IsolationForest
```

**Exercise:** Train on baseline telemetry and score held-out anomalies.

**Mastery check:** Compare with threshold rule; explain false positives.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 21: Time series

**Concept:** Time order matters; rolling averages summarize recent observations.

**Example:**
```
# df['cpu'].rolling(5).mean()
```

**Exercise:** Forecast next CPU using previous values; compare persistence baseline.

**Mastery check:** Report MAE on later observations.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 22: LLM prompts

**Concept:** A prompt provides instructions and context; output is not guaranteed true.

**Example:**
```
prompt = 'Summarize this synthetic alert; do not execute actions.'
```

**Exercise:** Design structured troubleshooting prompt and mocked response.

**Mastery check:** Reject unsupported actions and sensitive inputs.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 23: Embeddings and search

**Concept:** Vectors represent text for similarity search.

**Example:**
```
from sklearn.feature_extraction.text import TfidfVectorizer
```

**Exercise:** Build local TF-IDF retrieval over synthetic runbooks; compare conceptually with embeddings.

**Mastery check:** Retrieve relevant runbook for high CPU.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 24: RAG

**Concept:** Retrieval supplies relevant documents before generation.

**Example:**
```
# retrieve -> prompt -> answer with sources
```

**Exercise:** Build retrieval plus mocked or optional local LLM response.

**Mastery check:** Cite runbook; abstain when no relevant evidence.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 25: MLOps

**Concept:** Track model versions, metrics and deployment checks.

**Example:**
```
import mlflow
```

**Exercise:** Log parameters and metrics; save model artifact; add validation gate.

**Mastery check:** Reproduce experiment; reject worse model.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 26: Containers and CI

**Concept:** Containers package dependencies; CI runs tests automatically.

**Example:**
```
# docker compose up --build
```

**Exercise:** Write Dockerfile and Compose for API, Redis and worker; add test workflow.

**Mastery check:** Run tests and explain Kubernetes deployment concepts.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 27: Progress updates

**Concept:** Polling requests state periodically; WebSockets push updates.

**Example:**
```
# GET /runs/{id}
```

**Exercise:** Implement run status polling first; optional Django Channels WebSocket.

**Mastery check:** Progress reflects durable completed checks.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 28: Safe recovery

**Concept:** Guardrails constrain actions; rollback restores prior state.

**Example:**
```
# validate -> approve -> simulate -> verify -> rollback
```

**Exercise:** Add simulated allowlist, approval, audit and failure rollback tests.

**Mastery check:** Unauthorized or failed checks cannot trigger changes.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 29: Scale design

**Concept:** Bounded workers and batching prevent overload.

**Example:**
```
# 100 workers x 2 seconds/check => ideal 200 seconds for 10k
```

**Exercise:** Load-test simulated 10k jobs; measure throughput, retries and queue depth.

**Mastery check:** Explain bottlenecks and actual vs ideal throughput.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.

## Day 30: Mock interview

**Concept:** Teach-back demonstrates understanding.

**Example:**
```
# Demo POST run -> status -> anomaly -> runbook
```

**Exercise:** Demo project; write API, Redis TTL and Python function from memory; explain ML evaluation.

**Mastery check:** Document limitations and next learning steps.

**Interview practice:** Explain the concept, why it matters, a failure mode, how to test it, and how it fits NetHeal.
