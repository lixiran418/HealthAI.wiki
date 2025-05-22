
---

###  **1. Core Functionalities**
   - **AI-Powered Question Answering**:
     - Enable users to input symptoms or health-related queries.
     - Provide evidence-based responses using AI trained on medical data.
   - **Triage System**:
     - Assess urgency based on user responses and medical history.
     - Categorize users into priority levels (e.g., self-care, consult a doctor, emergency).
   - **User Profiles**:
     - Read user profiles with personal and medical details (e.g., age, gender, medical history, medications).
     - Store historical data for personalized recommendations, including chat history.
   - **Integration with Telemedicine Services**:
     - Provide options to book virtual consultations with healthcare providers.
   - **Educational Resources**:
     - Offer general health tips, preventive care guidelines, and FAQs.



### **2. Design and Development Plan**
#### 2.1. **AI Workflow Design**       
   - **Integrate with ChatGPT to build a triage recommendation system**:
     - Develop a scoring algorithm combining symptoms, user profile data (e.g., age, medical history), and urgency thresholds.
     - Output clear recommendations (e.g., "Self-care recommended" or "Consult a doctor within 24 hours").

#### 2.2. **System Architecture**
   - **Frontend**:
     - **Framework**: React Native for cross-platform mobile app development.
     - **UI/UX Design**:
       - Focus on simplicity and accessibility.
       - Use healthcare-friendly color schemes.
   - **Backend**:
     - **API Framework**: Node.js with Express or Python Django for handling user requests.
     - **ChatGPT API Integration**: Train with provided medical dataset.
     - **Database**:
       - **Relational Database (e.g., PostgreSQL)**: User profiles, medical history, and appointments.
       - **NoSQL Database (e.g., MongoDB)**: Chat logs, unstructured conversational data.
   - **Third-Party Integrations**:
     - Local healthcare services.

#### 2.3. **Development Timeline**
   - **Phase 1: Minimum Viable Product (MVP) Development (9 PM)**:
     - Develop user registration.
     - Build a user-friendly interface for web devices.
     - pure text
     - 1 typical sickness
     - fake health data
     - question-answer process
5.1 prompt hi to user with question (data collection xiaojin - backend xiran)
5.2 AI doctor provides QA list(xiao jin) - backend(xi ran)
5.3 conclusion and send summary to chatgpt(jin jun): summary and urgency
5.4 take action: contact GP with conclusion - backend(xi ran)
5.5 GP feedback with treatment - backend
   - **Phase 2: online service for internal use( 24 PM)**:
     - interact data source API and hosting big data set
     - transfer source data to training data.
     - AI data compliance verification
     - FVT testing for AI system
     - 10 typical sickness based on data size(10M token total)
     - front UX both web and mobile app
     - security: Ensure encryption of data in transit (using HTTPS/TLS); Implement secure user authentication
   - **Phase 3: audio interaction and digital doctor character (24 PM)**:
     - AI voice.
     - Monitor performance and reliability
     - Scalability
     - fix bugs for AI health system
     - collect user feedback, and plan for iterative improvements.
     - security: Comply with healthcare regulations for data privacy and security.
     - HADR and disaster recovery
     - Monitoring and Maintenance

### **4. Cost Plan**
---
