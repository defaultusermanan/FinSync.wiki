# How to Run FinSync

Follow these steps to run the FinSync application locally:

## Backend

1. **Navigate to the Backend Directory**
   ```bash
   cd backend
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Set Up Environment Variables**
   Create a `.env` file in the `backend/` directory with the following:
   ```env
   MONGO_URI=your-mongodb-uri
   SESSION_SECRET=your-secret-key
   ```

4. **Start the Backend Server**
   ```bash
   npm run dev
   ```

The backend server will be available at `http://localhost:4000/graphql`.

---

## Frontend

1. **Navigate to the Frontend Directory**
   ```bash
   cd frontend
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Start the Frontend Server**
   ```bash
   npm run dev
   ```

The frontend application will be available at `http://localhost:3000`.

---

## Accessing the Application

- **Frontend**: Open `http://localhost:3000` in your browser.
- **GraphQL Playground**: Open `http://localhost:4000/graphql` to test GraphQL queries and mutations.