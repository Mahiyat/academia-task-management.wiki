# Testing MVC (Model View Controller) Architecture with Mocha

## Author
Mahiyat Tanzim (MT)

## Introduction
The Model View Controller (MVC) architecture can be easily tested using Mocha unit testing tool. The steps are given below:

## Project Setup:

### Step 1: Install Dependencies
First, we install the required dependencies using yarn.

```bash
yarn add body-parser cors dotenv express express-async-handler helmet mongoose
yarn add nodemon
```

In `package.json`, add type, sourceType, and scripts, and also change main as follows:

```json
{
  "name": "mvc-mocha",
  "version": "1.0.0",
  "type": "module",
  "sourceType": "module",
  "main": "src/app.js",
  "scripts": {
    "start": "node .",
    "dev": "nodemon .",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "license": "MIT",
  "dependencies": {
    "body-parser": "^1.20.3",
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.21.1",
    "express-async-handler": "^1.2.0",
    "helmet": "^8.0.0",
    "mongoose": "^8.7.2",
    "nodemon": "^3.1.7"
  }
}
```

### Step 2: Create a Model
We create a model named Course in the file `src/models/Course.js`.

```js
import mongoose from 'mongoose';

const courseSchema = new mongoose.Schema({
  name: { type: String, required: true },
  description: { type: String }
});

const Course = mongoose.model('Course', courseSchema);

export default Course;
```

### Step 3: Define Controller for Course Model
We define `courseController.js` in the directory `src/controllers/` as follows:

```js
import courseServices from '../services/courseServices.js';

export const createNewCourse = async (req, res) => {
  try {
    const course = await courseServices.createNewCourse(req.body);
    res.status(201).json({ message: 'Course created!', course });
  } catch (err) {
    res.status(500).json({ message: 'Error creating course', error: err.message });
  }
};

export const getAllCourses = async (req, res) => {
  try {
    const courses = await courseServices.getAllCourses();
    res.status(200).json(courses);
  } catch (err) {
    res.status(500).json({ message: 'Error fetching courses', error: err.message });
  }
};
```

This controller handles the logic of the course, such as creating a new course and fetching courses.

### Step 4: Define the Routes
We define the routes for interacting with the Course resource in `src/routes/courseRoutes.js` as follows:

```js
import express from 'express';
import { createNewCourse, getAllCourses } from '../controllers/courseController.js';

const router = express.Router();

// Route to create a new course
router.post('/courses', createNewCourse);

// Route to get all courses
router.get('/courses', getAllCourses);

export default router;
```

### Step 5: Define the Services
We define an optional service layer in `src/services/courseServices.js`, which contains business logic. It can be useful for separating concerns, especially if we need to add more complex logic.

```js
import Course from '../models/Course.js';

const createNewCourse = async (courseData) => {
  const course = new Course(courseData);
  return await course.save();
};

const getAllCourses = async () => {
  return await Course.find();
};

export default {
  createNewCourse,
  getAllCourses
};
```

### Step 6: Setup `app.js` File
The main application file, `src/app.js` is initialized as follows:

```js
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';

import config from './config/index.js';
import { connectMongoDB } from './db.js';
import courseRoutes from './routes/courseRoutes.js';

const app = express();

app.use(express.json());
app.use(helmet());
app.use(cors(config.cors));

app.get('/_status', (req, res) => {
  res.status(200).json({ status: 'OK' });
});

connectMongoDB();

app.use('/api', courseRoutes);

app.listen(config.app.port, () => {
  console.log(`Example app listening on port ${config.app.port}`);
});
```

### Step 7: Setup Database Connection
The database setup is done in `src/db.js` as follows:

```js
import mongoose from 'mongoose';
import config from './config/index.js';

const DB_URI = config.mongo_uri;

async function connectMongoDB() {
  try {
    await mongoose.connect(DB_URI);
    console.log('mongodb connection successful');
  } catch (error) {
    console.error('failed to connect to mongodb', error);
  }
}

export { connectMongoDB };
```

### Step 8: Define Configurations
The configurations are defined in `src/config/index.js` as follows:

```js
import path from 'path';
import dotenv from 'dotenv';
dotenv.config({ path: path.resolve(process.cwd(), '.env') });

const config = {
  app: { port: 5000 },
  mongo_uri: process.env.MONGO_URI,
  cors:
    process.env.NODE_ENV === 'development'
      ? {
          origin: 'http://localhost:3000'
        }
      : {}
};

export default config;
```

### Step 9: Create Environment File
We create a `.env` file in the root directory to store the values of environment variables.

## Test Setup:

### Step 1: Install Testing Dependencies
First, we need to install Mocha, Chai (for assertions), Sinon (for mocking/stubbing), and Supertest (for testing routes).

```bash
yarn add mocha chai sinon supertest --dev
```

### Step 2: Create a Test Directory
We create a directory named `test` in the root directory for keeping all test files.

### Step 3: Test File for Model
In `test/models/courseModel.test.js`, we will mock the Mongoose model methods such as `save()` using Sinon.

```js
import { expect } from 'chai';
import sinon from 'sinon';
import Course from '../../src/models/Course.js';

describe('Course Model', () => {
  it('should create a new course', async () => {
    // Mock the course data
    const courseData = { name: 'Software Engineering', description: 'Intro to SE' };

    // Create a new course instance
    const course = new Course(courseData);

    // Stub the save method of the model
    const saveStub = sinon.stub(Course.prototype, 'save').resolves(courseData);

    // Call the save method and assert the outcome
    const result = await course.save();
    expect(result.name).to.equal('Software Engineering');
    expect(result.description).to.equal('Intro to SE');

    // Restore the stubbed save method
    saveStub.restore();
  });
});
```

### Step 4: Test File for Controller
In `test/controllers/courseController.test.js`, we will test the controller actions such as creating and fetching courses, mocking the Course model.

```js
import { expect } from 'chai';
import sinon from 'sinon';
import courseServices from '../../src/services/courseServices.js';
import { createNewCourse, getAllCourses } from '../../src/controllers/courseController.js';

describe('Course Controller', () => {
  let req, res;

  beforeEach(() => {
    req = {
      body: { name: 'Software Engineering', description: 'Intro to SE' }
    };
    res = {
      status: sinon.stub().returnsThis(),
      json: sinon.stub()
    };
  });

  afterEach(() => {
    sinon.restore(); // Restore stubbed functions after each test
  });

  describe('createCourse', () => {
    it('should create a new course and return status 201', async () => {
      // Stub the courseServices.createCourse method
      sinon.stub(courseServices, 'createNewCourse').resolves(req.body);

      // Call the createCourse controller
      await createNewCourse(req, res);

      // Verify the response status and json
      expect(res.status.calledWith(201)).to.be.true;
      expect(res.json.calledWith({ message: 'Course created!', course: req.body })).to.be.true;
    });
  });

  describe('getCourses', () => {
    it('should fetch all courses and return status 200', async () => {
      const courses = [{ name: 'Software Engineering', description: 'Intro to SE' }];

      // Stub the courseServices.getCourses method
      sinon.stub(courseServices, 'getAllCourses').resolves(courses);

      // Call the getCourses controller
      await getAllCourses(req, res);

      // Verify the response status and json
      expect(res.status.calledWith(200)).to.be.true;
      expect(res.json.calledWith(courses)).to.be.true;
    });
  });
});
```

### Step 5: Test File for Routes
To test the routes, we will use Supertest to simulate HTTP requests to the Express app. The contents of `test/routes/courseRoutes.test.js` is as follows:

```js
import request from 'supertest';
import { expect } from 'chai';
import app from '../../src/app.js'; // Import the Express app

describe('Course Routes', () => {
  describe('POST /courses', () => {
    it('should create a new course', (done) => {
      request(app)
        .post('/api/courses')
        .send({ name: 'Software Engineering', description: 'Intro to SE' })
        .expect(201)
        .expect((res) => {
          expect(res.body.message).to.equal('Course created!');
        })
        .end(done);
    });
  });

  describe('GET /courses', () => {
    it('should return all courses', (done) => {
      request(app)
        .get('/api/courses')
        .expect(200)
        .expect((res) => {
          expect(res.body).to.be.an('array');
        })
        .end(done);
    });
  });
});
```

Note that, we can also test the routes in Postman.

### Step 6: Setup Babel
Install the babel dependencies as follows:

```bash
yarn add @babel/core @babel/preset-env @babel/register --dev
```

Next, create a `.babelrc` file in the root directory as follows:

```json
{
  "presets": ["@babel/preset-env"]
}
```

### Step 7: Run the Tests
To run all the tests using Mocha, we first update our `package.json` with the test script. The final `package.json` will look like this:

```json
{
  "name": "mvc-mocha",
  "version": "1.0.0",
  "type": "module",
  "sourceType": "module",
  "main": "src/app.js",
  "scripts": {
    "start": "node .",
    "dev": "nodemon .",
    "test": "mocha --recursive --require @babel/register"
  },
  "license": "MIT",
  "dependencies": {
    "body-parser": "^1.20.3",
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.21.1",
    "express-async-handler": "^1.2.0",
    "helmet": "^8.0.0",
    "mongoose": "^8.7.2",
    "nodemon": "^3.1.7"
  }
}
```

Then we run the tests with:

```bash
yarn test
```

This is the result after running the tests:<br>
![Mocha MVC Test Output](resources/images/mocha_test_result.png)
