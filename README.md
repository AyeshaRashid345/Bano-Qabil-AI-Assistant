Bano Qabil AI Assistant

A simple AI assistant that answers questions about Bano Qabil using information collected from its official website.

About the Project

This project is built using Retrieval-Augmented Generation (RAG). It helps users find information about Bano Qabil, its courses, registration, and training programs.

Technologies Used

- Python
- Google Colab
- BeautifulSoup
- Requests
- Gemini Embedding API
- Pinecone Vector Database
- Groq API

How It Works

1. Collect information from the Bano Qabil website.
2. Extract and clean website content.
3. Split the content into smaller text chunks.
4. Generate embeddings using Gemini.
5. Store embeddings in Pinecone.
6. Retrieve relevant information based on the user's question.
7. Generate answers using Groq.

Website Sources

- https://banoqabil.pk
- https://banoqabil.pk/about
- https://banoqabil.pk/courses
- https://banoqabil.pk/news
- https://banoqabil.pk/faq
- https://banoqabil.pk/students

Hallucination Testing

The assistant was tested with different questions:

- What is Bano Qabil?
- Which courses are available?
- How can someone register?
- Does Bano Qabil guarantee a job to every student?
- What is the exact salary after completing a course?
- Who is the founder?

The assistant answered questions using retrieved website information and refused to provide unsupported information about jobs, salaries, and the founder.

Some answers required improvements in retrieval and response generation.

Future Improvements

- Add a simple chat interface.
- Improve course information retrieval.
- Add Urdu language support.
- Improve response speed and accuracy.

Project Purpose

This project was created as a practical learning experience to understand RAG, embeddings, vector databases, and AI-powered question answering.