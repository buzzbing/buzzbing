# Hi there

##  Projects  


### 1. Advertisement Image Generation

Engineered a system to generate custom, on-brand visual content. In this project, image generation models were fine-tuned on proprietary brand images to generate advertisements.

**Business Impact:**
*   **Accelerated Content Creation:** Reduced image creation time from hours to minutes.
*   **Enhanced Brand Consistency:** Ensured all generated visuals adhere strictly to brand guidelines.
*   **Scalable & Cost-Effective:** Provided a scalable alternative to expensive photoshoots and design agency fees.

**Technologies:** `Stable Diffusion`, `Flux`, `ComfyUI`, `ControlNet`, `IPAdapter`, `SAM`, `PyTorch`

🔗[Link to Repo](https://github.com/buzzbing/comfyui-workflows)

---

### 2. Article Generation Agent with Gemini and Google as Search Tool
Developed an article generation agent with Google Search Engine as search tool and Gemini-2.5-flash as LLM model.

**Key Features:**
* **Plan Generation:** LLM generates a plan for the article.
* **Search Tool:** Search tool crawls through the web to scrape relevant information.
* **Generation:** Based on the information retrieved, an article is generated.
* **Evaluation:** An LLM-based evaluation is carried out to pinpoint the shortcomings of the article and regeneration is carried out.
  
**Technologies:** `LangGraph`, `Python`

🔗[Link to Repo](https://github.com/buzzbing/langgraph-essay-agent)

---

### 3. Object Detection and Annotation Application
Developed an application to detect fish in images and generate COCO-format annotations using a pre-trained PyTorch model.

**Key Feature:**
* **Object Detection:** Implemented fish detection from image URLs using a PyTorch-based object detection model
* **Object Annotation:** Generated COCO-compliant annotations
* **API Integration:** Built a RESTful API with health check endpoints
* **Containerization:** Containerized the application with Docker for consistent deployment across environments
* **Deployment:** Integrated GitHub Actions with a self-hosted (local) runner for automated CI/CD workflows
* **Testing:** Added automated testing to ensure reliability and maintainable codebase

**Technologies:** `Python`, `PyTorch`, `FastAPI`, `Docker`, `Github Actions`, `OpenCV`

🔗[Link to Repo](https://github.com/buzzbing/batch-image-labeling)

---

### 4. Multimedia Analysis Engine
In this project, an end-to-end pipeline that orchestrates multiple AI models to analyze and understand multimedia content was built. Here, data in multiple formats text, images, videos and audios were transformed into texts to identify media sentiment and obtain insights. 


**Key Features:**
* **Automated Summarization:** Generates coherent text description based on both visual events and spoken dialogue.
* **Content & Sentiment Analysis:** Identifies key objects, people, topics, and overall sentiment.

**Technologies:** `Python`, `PyTorch`, `Intern-VL2`, `MPLUG-Owl`, `FFmpeg`, `OpenAI GPT-4o`, `Whisper`, `CLIP`

---

### 5. RAG for Review Analysis

In this project, multilingual product reviews were embedded and stored in vector database **Milvus** with sentiment attached as metadata to retrieve positive and negative customer feedbacks on prodcuts. The system performed semantic search and enabled LLMs to generate accurate, context-aware answers based on proprietary information.

**Technologies Used:**
- `LangChain`, `GPT-4`, `intfloat/multilingual-e5-large`, `Milvus`, `PyTorch`, `FastAPI`, `Docker`


