# AI Debugging Assistant

## Project Overview

**AI Debugging Assistant** is a web-based tool designed to assist software support personnel and developers in identifying the causes of runtime errors and stack traces. By leveraging large language models (LLMs) and retrieval-augmented generation (RAG), the assistant provides clear, structured debugging insights—saving time and reducing reliance on senior engineering resources.

This tool addresses a key operational challenge in software support: the time-consuming and often manual process of diagnosing bugs, especially for newer team members who may lack deep domain familiarity. With the AI Debugging Assistant, teams can accelerate root cause analysis and improve resolution accuracy.

---

## Use Case & Workflow

### **Primary Users**
- Software support engineers
- QA/test engineers
- Junior developers
- Customer support specialists escalating technical issues

### **Workflow**
1. User inputs an error message, stack trace, or log snippet into the web interface.
2. The assistant:
   - Analyzes the error via LLM with custom prompt templates.
   - Searches a vector database for similar known issues (RAG).
   - Outputs a structured response that includes:
     - A summary of the issue
     - Probable root cause(s)
     - Suggested fix(es)
     - Reference documentation or related bugs

This reduces triage time and promotes consistent responses across support interactions.

---

## AI Features to Be Implemented

| Feature | Description | Relevance |
|--------|-------------|-----------|
| **Prompt Engineering** | Custom prompts to interpret stack traces and user-provided logs | Ensures accurate natural language understanding |
| **Structured Outputs** | Outputs include fixed-format sections: `Summary`, `Root Cause`, `Fix`, `References` | Enhances readability and consistency |
| **RAG + Vector Database** | Retrieve relevant historical issues, docs, or logs | Enables evidence-based suggestions |
| **Evaluation Framework** | Collect feedback on suggestions for continuous tuning | Ensures model outputs are improving over time |
| **Observability Tools** | Monitor assistant usage, error patterns, and performance | Useful for diagnosing the tool itself and team needs |

---

## Technical Approach

### **Architecture Overview**
- **Frontend:** Angular (Typescript)
- **Backend:** Python + FastAPI
- **LLM Provider:** OpenAI API (GPT-5)
- **Vector Store:** Weaviate for storing logs, past errors, and documentation
- **Embedding Model:** OpenAI’s `text-embedding-3-small` or similar
- **Deployment (Optional):** local Dockerized deployment
- **Monitoring and Observability:** PostHog or Sentry

---

## Example Prompts & Expected Outputs

### **Example 1**

#### Prompt
```
No space left on device: '/msm-data/dicom_root/none/c0118cc855be385bdec9d71c6df4575f3495e530cd8a0b789a1703fe5535ca55/fa80b67ba>
Traceback (most recent call last):
  File "/usr/local/lib/python2.7/site-packages/microservices/importDICOM.py", line 220, in _do_import
  File "/usr/local/lib/python2.7/site-packages/microservices/importDICOM.py", line 284, in import_dcminfo
  File "/usr/local/lib/python2.7/site-packages/MSClassifyCommon/MSMdicom.py", line 1258, in import_dicom
  File "/usr/local/lib/python2.7/site-packages/MSClassifyCommon/MSMdicom.py", line 1253, in maybe_make_jpegs
  File "/usr/local/lib/python2.7/site-packages/MSClassifyCommon/logging_decorator.py", line 30, in wrapper
  File "/usr/local/lib/python2.7/site-packages/MSClassifyCommon/MSMdicom.py", line 136, in imsave
  File "/usr/local/lib/python2.7/site-packages/skimage/io/_io.py", line 143, in imsave
    return call_plugin('imsave', fname, arr, plugin=plugin, **plugin_args)
  File "/usr/local/lib/python2.7/site-packages/skimage/io/manage_plugins.py", line 214, in call_plugin
    return func(*args, **kwargs)
  File "/usr/local/lib/python2.7/site-packages/skimage/io/_plugins/pil_plugin.py", line 260, in imsave
    img.save(fname, format=format_str, **kwargs)
  File "/usr/local/lib/python2.7/site-packages/PIL/Image.py", line 1932, in save
    fp = builtins.open(filename, "w+b")
IOError: [Errno 28] No space left on device: '/msm-data/dicom_root/none/c0118cc855be385bdec9d71c6df4575f3495e530cd8a0b789a1703fe553>
```

#### Output
---
**Summary:**
During DICOM import, the application failed to write a file because the disk is out of space.  Free up some disk space and try again.

**Likely Root Cause:**
The disk partition `/msm-data` has run out of available space. 

**Suggested Fix:**
- Check available disk space using `df -h`.
- Use service tool "..." to remove older cache data.
- Re-import the DICOM Series via ...
- Consider disk expansion with customer.
- Alert Engineering to the error.

**References:**
- [Python IOError: Errno 28 – No space left on device](https://stackoverflow.com/questions/38973780/ioerror-errno-28-no-space-left-on-device)
- [Linux Command: df -h](https://man7.org/linux/man-pages/man1/df.1.html)
- [scikit-image imsave documentation](https://scikit-image.org/docs/stable/api/skimage.io.html#skimage.io.imsave)


---

## Evaluation Strategy

To ensure the AI Debugging Assistant is accurate, useful, and continuously improving, we will use a **multi-pronged evaluation approach** across both qualitative and quantitative dimensions:

### **1. User Feedback Collection**
- Thumbs-up/down buttons to gather immediate user sentiment.
- Optional comments to provide corrections or other feedback context.

### **2. Resolution Effectiveness**
- Track whether users report the issue as “resolved” after using the tool.
- **Fix Success Rate (%)** = `# of confirmed resolutions / total issues submitted`

### **3. Accuracy Audits**
- Quarterly reviews by senior developers on ~10% of responses.
- Scores assigned for accuracy, relevance, and clarity.

### **4. Evaluation Metrics**
| Metric Name            | Description                                        |
|------------------------|----------------------------------------------------|
| 👍 / 👎 Ratio          | Ratio of positive to negative user feedback        |
| Resolution Rate        | % of errors that were marked "resolved"            |
| Audit Score (1–3)      | Reviewer-assigned score on technical accuracy      |
| RAG Match Relevance    | % of top-3 retrieved documents rated “helpful”     |

---

## Observability Plan

To ensure reliability, performance, and continuous improvement of the AI Debugging Assistant, we will implement a robust observability layer covering system behavior, user interaction, and AI response quality.

### **1. AI Usage Monitoring**
- Track usage volume, most common error types, and LLM response latency.
- Monitor token usage and associated API costs.

**Tools:** PostHog

### **2. System & API Performance**
- Monitor backend uptime, response times, and failure rates.
- Alert on LLM timeouts or vector DB failures.

**Tools:** Sentry, Langfuse, FastAPI logs

### **3. LLM Prompt & Response Tracking**
- Log each prompt/response with metadata (input type, model used, latency).
- Flag issues like hallucinated or low-relevance responses.

**Tools:** Langfuse, custom logging

### **4. Logs**
- Maintain backend logs for vector hits/misses and system errors.

**Tools:** Sentry

### Sample Dashboard Metrics
| Metric Name                | Description                                |
|----------------------------|--------------------------------------------|
| Daily Active Users         | How many people used the assistant         |
| Average Response Time      | Time to return AI suggestions              |
| Resolution Rate            | Percentage of successfully resolved errors |
| Most Common Errors         | Trends across stack traces or logs         |
| Prompt Error Rate          | % of prompts resulting in malformed output |

---

## Future Improvements
- Upload log files (instead of copy & paste text)
- Integration with GitLab to create tickets
- Look for other problems in logs
---

## Submission & Repository Info

This README represents a technical proposal for my final project.

- **Repository:** https://github.com/jmaton/section_ai_mmba
- **Author:** Jonathan Maton
- **Course:** AI for Programmers Mini-MBA

---
