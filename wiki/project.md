# Project Name: Check-In Web App

#### Project Description: Ann Arbor Exploration & Check-In App
Our project revolves around creating an engaging and user-centric web application designed to showcase the vibrant and diverse landscape of Ann Arbor, Michigan. This Ann Arbor Exploration & Check-In App serves as a digital gateway for residents and visitors alike to discover the city's renowned restaurants, hangout spots, events, and valuable resources.

Key Features:

Interactive Exploration Map
At the heart of our application lies an interactive map that paints a comprehensive picture of Ann Arbor's culinary and recreational scene. Users can seamlessly navigate through the city, exploring a curated list of restaurants and hangout places, each annotated with rich descriptions and valuable insights.

Event Integration
We integrate real-time event data to enhance the user experience further. Users can stay up-to-date with upcoming events, exhibitions, and gatherings within Ann Arbor, adding a layer of cultural enrichment to their exploration.

User Check-Ins and Pinpoints
Our app empowers users to actively participate in the Ann Arbor experience. By enabling check-ins at their favorite spots, users leave a digital footprint, marking their presence and sharing their insights. These pinpoints on the map serve as a testament to the community's vibrant engagement and add a personal touch to the city's exploration.

Technological Foundation:

Mapping with ArcGIS: We leverage the power of ArcGIS to provide a visually stunning and informative map interface that guides users through Ann Arbor's gems.

ReactJS and TypeScript: Our frontend is built on ReactJS and TypeScript, ensuring a responsive and user-friendly interface.

State Management: For efficient data handling, we employ React Query to manage server state and deliver real-time updates.

User Authentication: Security is paramount, and we implement robust user authentication mechanisms to safeguard user data.

Testing with Cypress and Jest: To ensure reliability, we conduct end-to-end and unit testing using Cypress and Jest, respectively.

By creating this Ann Arbor Exploration & Check-In App, we aim to offer residents and visitors a dynamic tool for uncovering the city's hidden treasures, staying informed about events, and actively participating in the Ann Arbor community. Our goal is to foster a sense of connection, exploration, and celebration within this vibrant city.


## Scope

### Technology Stack

- **Frontend (ReactJS, TypeScript, and React Query)**

  - **User Interface**:
    - Design a user-friendly interface for check-ins, picture uploads, and viewing check-in history.
  - **User Authentication**:
    - Implement user authentication and authorization.
  - **Map Integration**:
    - Integrate ArcGIS for location-based functionality.
  - **React Query**:
    - Utilize React Query for server state management and data fetching.
  - **Image Storage**:
    - Implement image uploads and storage using a cloud service (e.g., AWS S3).
  - **State Management**:
    - Manage application state using React Query.
  - **Form Handling**:
    - Use React Query's form handling for CRUD operations.
  - **Error Handling**:
    - Implement error handling and user feedback.
  - **Optimistic Updates**:
    - Explore React Query's optimistic updates for a smoother user experience.

- **Backend (.NET or Java)**
  - **API Design**:
    - Design RESTful API endpoints for authentication, check-ins, and image uploads.
  - **Database**:
    - Choose a database system (SQL/NoSQL) for user data, check-ins, and image metadata.
  - **Authentication**:
    - Implement secure user authentication (JWT/OAuth 2.0).
  - **Image Handling**:
    - Develop endpoints for image uploads and retrieval.
  - **Business Logic**:
    - Implement core application logic.
  - **Integration with ArcGIS**:
    - Integrate with ArcGIS for geospatial data.
  - **Validation and Security**:
    - Ensure input validation and security.

## Image Processing

- Implement image processing for resizing and optimizing user-uploaded images.

## Deployment and Scaling

- Deploy frontend and backend to cloud hosting platforms.
- Configure load balancing, auto-scaling, and monitoring.

## Testing (Cypress and Jest)

- **End-to-End Testing (Cypress)**:
  - Use Cypress for end-to-end testing to validate user interactions, user flows, and the user interface.
- **Unit and Snapshot Testing (Jest)**:
  - Use Jest for unit testing of individual functions and components, as well as for snapshot testing to capture and verify UI component rendering.
- **Integration Testing**:
  - Combine Cypress and Jest for integration testing to ensure seamless interactions between frontend and backend components.
- **Test Automation**:
  - Set up automated testing pipelines for Cypress and Jest to ensure comprehensive test coverage.
- **Reporting and Feedback**:
  - Utilize reporting features provided by Cypress and Jest to monitor test results and identify issues.

## Documentation and Support

- Provide developer and API documentation.
- Offer user support channels.

## Legal and Privacy Compliance

- Ensure compliance with data privacy laws (e.g., GDPR).

## Maintenance and Updates

- Plan for ongoing maintenance, bug fixes, and feature updates.

## Monitoring and Analytics

- Implement monitoring and analytics tools for tracking app usage.

