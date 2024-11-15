# Academia

Project URL: https://github.com/Mahiyat/academia-task-management

## Table of Contents
- [Course](#course)
    - [POST createNewCourse](#post-createnewcourse)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getAllCourses](#get-getallcourses)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [PUT updateCourse](#put-updatecourse)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getCourseByID](#get-getcoursebyid)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getCourseBySemester](#get-getcoursebysemester)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [Teacher](#teacher)
    - [GET getAllTeachers](#get-getallteachers)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [PUT updateTeacher](#put-updateteacher)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [Kanban Board](#kanban-board)
    - [POST createBoard](#post-createboard)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getAllBoards](#get-getallboards)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getBoardById](#get-getboardbyid)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getBoardByCourseId](#get-getboardbycourseid)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [PUT updateBoard](#put-updateboard)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [DELETE deleteBoard](#delete-deleteboard)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [Task](#task)
    - [POST createTask](#post-createtask)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getTasksByBoardAndStatus](#get-gettasksbyboardandstatus)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [PUT updateTask](#put-updatetask)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getTaskByBoard](#get-gettaskbyboard)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [DELETE deleteTask](#delete-deletetask)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [Workflow](#workflow)
    - [POST generateSuggestions](#post-generatesuggestions)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [Semester](#semester)
    - [GET getAllSemesters](#get-getallsemesters)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [POST createSemester](#post-createsemester)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [PUT updateSemester](#put-updatesemester)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [PUT addExamCommittee](#put-addexamcommittee)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [SemesterProgressTracking](#semesterprogresstracking)
    - [GET getSemesterProgress](#get-getsemesterprogress)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getAllSemestersProgress](#get-getallsemestersprogress)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [PerformanceTrackingTeacher](#performancetrackingteacher)
    - [GET getTeacher](#get-getteacher)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getTeacherById](#get-getteacherbyid)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getTeacherCourse](#get-getteachercourse)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [PerformanceTrackingChairman](#performancetrackingchairman)
    - [GET getSemesters](#get-getsemesters)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getCoursesBySemester](#get-getcoursesbysemester)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getAllTeacher](#get-getallteacher)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
    - [GET getTeacherCourses](#get-getteachercourses)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [TeacherDashboard](#teacherdashboard)
    - [GET showPriorityTasks](#get-showprioritytasks)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [ReportGeneration](#reportgeneration)
    - [GET getCourseReport](#get-getcoursereport)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [SemesterProgressExam Committee](#semesterprogressexam-committee)
    - [GET getSemesterProgress](#get-getsemesterprogress)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [MessagingSystem](#messagingsystem)
    - [POST sendMessage](#post-sendmessage)
        - [Params](#params)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)
- [ClassTutOverview](#classtutoverview)
    - [GET getClassTutOverview](#get-getclasstutoverview)
        - [Responses](#responses)
        - [Responses Data Schema](#responses-data-schema)

---
# Course

## POST createNewCourse

POST /api/courses/

> Body Parameters

```json
{
  "courseCode": "ENG102",
  "courseName": "English Literature",
  "courseCredit": 3,
  "courseType": "Theory",
  "contactHours": 39,
  "expectedNoOfClasses": 10,
  "expectedNoOfTutorials": 3,
  "noOfClassesTaken": 5,
  "noOfTutorialsTaken": 2,
  "courseTeachers": null,
  "semester": null
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|body|body|object| no |none|
|» courseCode|body|string| yes |none|
|» courseName|body|string| yes |none|
|» courseCredit|body|integer| yes |none|
|» courseType|body|string| yes |none|
|» contactHours|body|integer| yes |none|
|» expectedNoOfClasses|body|integer| yes |none|
|» expectedNoOfTutorials|body|integer| yes |none|
|» noOfClassesTaken|body|integer| yes |none|
|» noOfTutorialsTaken|body|integer| yes |none|
|» courseTeachers|body|null| yes |none|
|» semester|body|null| yes |none|

> Response Examples

```json
{
  "message": "Course created!",
  "course": {
    "courseCode": "ENG102",
    "courseName": "English Literature",
    "courseCredit": 3,
    "courseType": "Theory",
    "contactHours": 39,
    "expectedNoOfClasses": 10,
    "expectedNoOfTutorials": 3,
    "noOfClassesTaken": 5,
    "noOfTutorialsTaken": 2,
    "courseTeachers": null,
    "semester": null,
    "_id": "67370951da9125a03466e09f",
    "__v": 0
  }
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|Inline|

### Responses Data Schema

HTTP Status Code **201**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» message|string|true|none||none|
|» course|object|true|none||none|
|»» courseCode|string|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCredit|integer|true|none||none|
|»» courseType|string|true|none||none|
|»» contactHours|integer|true|none||none|
|»» expectedNoOfClasses|integer|true|none||none|
|»» expectedNoOfTutorials|integer|true|none||none|
|»» noOfClassesTaken|integer|true|none||none|
|»» noOfTutorialsTaken|integer|true|none||none|
|»» courseTeachers|null|true|none||none|
|»» semester|null|true|none||none|
|»» _id|string|true|none||none|
|»» __v|integer|true|none||none|

## GET getAllCourses

GET /api/courses

> Response Examples

```json
[
  {
    "_id": "672254752aa1c8c9c3b536e4",
    "courseCode": "CSE203",
    "courseName": "Data Structures",
    "courseCredit": 3,
    "courseType": "Core",
    "contactHours": 45,
    "expectedNoOfClasses": 15,
    "expectedNoOfTutorials": 3,
    "noOfClassesTaken": 13,
    "noOfTutorialsTaken": 2,
    "semester": {
      "_id": "672dd80793fa89dc85341288",
      "semesterTitle": "1st Year 1st Semester",
      "semesterYear": 2023,
      "semesterNo": 1,
      "courses": [
        "672254752aa1c8c9c3b536e4",
        "67225f332aa1c8c9c3b536f2"
      ],
      "examCommittee": null,
      "sessionYear": "2023-24",
      "programType": "Undergraduate"
    },
    "courseTeachers": [
      {
        "_id": "67226b632aa1c8c9c3b53702",
        "firstName": "Dr. Md. Imdadul",
        "lastName": "Islam",
        "email": "michaeljohnson@example.com",
        "phoneNumber": "555-555-5555",
        "designation": "Professor",
        "courses": [
          null
        ],
        "__v": 1
      }
    ]
  },
  {
    "_id": "67225f332aa1c8c9c3b536f2",
    "courseCode": "CSE101",
    "courseName": "Mathematics",
    "courseCredit": 3,
    "courseType": "Theory",
    "contactHours": 45,
    "expectedNoOfClasses": 15,
    "expectedNoOfTutorials": 5,
    "noOfClassesTaken": 10,
    "noOfTutorialsTaken": 1,
    "semester": {
      "_id": "672dd80793fa89dc85341288",
      "semesterTitle": "1st Year 1st Semester",
      "semesterYear": 2023,
      "semesterNo": 1,
      "courses": [
        "672254752aa1c8c9c3b536e4",
        "67225f332aa1c8c9c3b536f2"
      ],
      "examCommittee": null,
      "sessionYear": "2023-24",
      "programType": "Undergraduate"
    },
    "courseTeachers": [
      {
        "_id": "67226b632aa1c8c9c3b53704",
        "firstName": "Dr. Md. Musfique",
        "lastName": "Anwar",
        "email": "musfiqueanwar@example.com",
        "phoneNumber": "333-333-3333",
        "designation": "Professor",
        "courses": [
          null
        ],
        "__v": 1
      }
    ]
  },
  {
    "_id": "67225f5b2aa1c8c9c3b536f4",
    "courseCode": "CSE109",
    "courseName": "Structured Programming Language",
    "courseCredit": 3,
    "courseType": "Thoery",
    "contactHours": 45,
    "expectedNoOfClasses": 15,
    "expectedNoOfTutorials": 5,
    "noOfClassesTaken": 0,
    "noOfTutorialsTaken": 0,
    "semester": null,
    "courseTeachers": [
      {
        "_id": "67226b632aa1c8c9c3b53703",
        "firstName": "Dr. Md. Golam",
        "lastName": "Moazzem",
        "email": "golammoazzem@example.com",
        "phoneNumber": "444-444-4444",
        "designation": "Professor",
        "courses": [
          null
        ],
        "__v": 1
      }
    ]
  },
  {
    "_id": "6724d0fdd52c5e11975e79fb",
    "courseCode": "CSE301",
    "courseName": "Management",
    "courseCredit": 3,
    "courseType": "Core",
    "contactHours": 40,
    "expectedNoOfClasses": 15,
    "expectedNoOfTutorials": 3,
    "noOfClassesTaken": 10,
    "noOfTutorialsTaken": 1,
    "courseTeachers": [],
    "semester": null,
    "__v": 0
  },
  {
    "_id": "6724d153d52c5e11975e79fd",
    "courseCode": "SE101",
    "courseName": "Software Engineering",
    "courseCredit": 3,
    "courseType": "Core",
    "contactHours": 45,
    "expectedNoOfClasses": 30,
    "expectedNoOfTutorials": 10,
    "noOfClassesTaken": 15,
    "noOfTutorialsTaken": 5,
    "courseTeachers": [],
    "semester": null,
    "__v": 0
  },
  {
    "_id": "6724d5be1d2d34297bf95420",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724d68299259061d80dcad3",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724d769c19015b93aacf5b5",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724d8302cd3ca00cfd56095",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724d95ec0cb8ffd288c6639",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724d9948d14360c3bf4be43",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724da8facbbe04bdffe6341",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724dab2ee99b371f15b5759",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724db27768b9c29de31cb86",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724dbde2013814f3c6ab370",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724dc3d9d3093ace81d6958",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724e2a6e9894f14c32f091b",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724e3df362641ff64e36d27",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724e4f937376b32737fb7f8",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724e6042a6a29c3ad426f04",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724e6438c0f91effeec0534",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724e6e6e73c3304c2638360",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724e951ba4592ea5ed9348f",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724ea6f25466d39da357dc1",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724ebbc7baf929a759ef8a1",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724ec9f2aaf3503a0999c7e",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724ecb121abc8513cc9795b",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724ee8830b0954647d4d4c2",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724fdc9af35eec6f6141870",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "6724fe50fd5bcb8f74b63eb3",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "672500d272f852e5594f5d9c",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "67251489b66912f861982d61",
    "courseTeachers": [],
    "__v": 0
  },
  {
    "_id": "672515484e5155608f7623b6",
    "courseTeachers": [],
    "__v": 0
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» courseCode|string|true|none||none|
|» courseName|string|true|none||none|
|» courseCredit|integer|true|none||none|
|» courseType|string|true|none||none|
|» contactHours|integer|true|none||none|
|» expectedNoOfClasses|integer|true|none||none|
|» expectedNoOfTutorials|integer|true|none||none|
|» noOfClassesTaken|integer|true|none||none|
|» noOfTutorialsTaken|integer|true|none||none|
|» semester|object¦null|true|none||none|
|»» _id|string|true|none||none|
|»» semesterTitle|string|true|none||none|
|»» semesterYear|integer|true|none||none|
|»» semesterNo|integer|true|none||none|
|»» courses|[string]|true|none||none|
|»» examCommittee|null|true|none||none|
|»» sessionYear|string|true|none||none|
|»» programType|string|true|none||none|
|» courseTeachers|[object]|true|none||none|
|»» _id|string|true|none||none|
|»» firstName|string|true|none||none|
|»» lastName|string|true|none||none|
|»» email|string|true|none||none|
|»» phoneNumber|string|true|none||none|
|»» designation|string|true|none||none|
|»» courses|[null]|true|none||none|
|»» __v|integer|true|none||none|
|» __v|integer|true|none||none|

## PUT updateCourse

PUT /api/courses/672254752aa1c8c9c3b536e4

> Response Examples

```json
{
  "message": "Course updated successfully",
  "course": {
    "_id": "672254752aa1c8c9c3b536e4",
    "courseCode": "CSE203",
    "courseName": "Data Structures",
    "courseCredit": 3,
    "courseType": "Core",
    "contactHours": 45,
    "expectedNoOfClasses": 15,
    "expectedNoOfTutorials": 3,
    "noOfClassesTaken": 13,
    "noOfTutorialsTaken": 2,
    "semester": {
      "_id": "672dd80793fa89dc85341288",
      "semesterTitle": "1st Year 1st Semester",
      "semesterYear": 2023,
      "semesterNo": 1,
      "courses": [
        "672254752aa1c8c9c3b536e4",
        "67225f332aa1c8c9c3b536f2"
      ],
      "examCommittee": null,
      "sessionYear": "2023-24",
      "programType": "Undergraduate"
    },
    "courseTeachers": [
      {
        "_id": "67226b632aa1c8c9c3b53702",
        "firstName": "Dr. Md. Imdadul",
        "lastName": "Islam",
        "email": "michaeljohnson@example.com",
        "phoneNumber": "555-555-5555",
        "designation": "Professor",
        "courses": [
          null
        ],
        "__v": 1
      }
    ]
  }
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» message|string|true|none||none|
|» course|object|true|none||none|
|»» _id|string|true|none||none|
|»» courseCode|string|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCredit|integer|true|none||none|
|»» courseType|string|true|none||none|
|»» contactHours|integer|true|none||none|
|»» expectedNoOfClasses|integer|true|none||none|
|»» expectedNoOfTutorials|integer|true|none||none|
|»» noOfClassesTaken|integer|true|none||none|
|»» noOfTutorialsTaken|integer|true|none||none|
|»» semester|object|true|none||none|
|»»» _id|string|true|none||none|
|»»» semesterTitle|string|true|none||none|
|»»» semesterYear|integer|true|none||none|
|»»» semesterNo|integer|true|none||none|
|»»» courses|[string]|true|none||none|
|»»» examCommittee|null|true|none||none|
|»»» sessionYear|string|true|none||none|
|»»» programType|string|true|none||none|
|»» courseTeachers|[object]|true|none||none|
|»»» _id|string|false|none||none|
|»»» firstName|string|false|none||none|
|»»» lastName|string|false|none||none|
|»»» email|string|false|none||none|
|»»» phoneNumber|string|false|none||none|
|»»» designation|string|false|none||none|
|»»» courses|[null]|false|none||none|
|»»» __v|integer|false|none||none|

## GET getCourseByID

GET /api/courses/672254752aa1c8c9c3b536e4

> Response Examples

```json
{
  "_id": "672254752aa1c8c9c3b536e4",
  "courseCode": "CSE203",
  "courseName": "Data Structures",
  "courseCredit": 3,
  "courseType": "Core",
  "contactHours": 45,
  "expectedNoOfClasses": 15,
  "expectedNoOfTutorials": 3,
  "noOfClassesTaken": 13,
  "noOfTutorialsTaken": 2,
  "semester": {
    "_id": "672dd80793fa89dc85341288",
    "semesterTitle": "1st Year 1st Semester",
    "semesterYear": 2023,
    "semesterNo": 1,
    "courses": [
      "672254752aa1c8c9c3b536e4",
      "67225f332aa1c8c9c3b536f2"
    ],
    "examCommittee": null,
    "sessionYear": "2023-24",
    "programType": "Undergraduate"
  },
  "courseTeachers": [
    {
      "_id": "67226b632aa1c8c9c3b53702",
      "firstName": "Dr. Md. Imdadul",
      "lastName": "Islam",
      "email": "michaeljohnson@example.com",
      "phoneNumber": "555-555-5555",
      "designation": "Professor",
      "courses": [
        null
      ],
      "__v": 1
    }
  ]
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» courseCode|string|true|none||none|
|» courseName|string|true|none||none|
|» courseCredit|integer|true|none||none|
|» courseType|string|true|none||none|
|» contactHours|integer|true|none||none|
|» expectedNoOfClasses|integer|true|none||none|
|» expectedNoOfTutorials|integer|true|none||none|
|» noOfClassesTaken|integer|true|none||none|
|» noOfTutorialsTaken|integer|true|none||none|
|» semester|object|true|none||none|
|»» _id|string|true|none||none|
|»» semesterTitle|string|true|none||none|
|»» semesterYear|integer|true|none||none|
|»» semesterNo|integer|true|none||none|
|»» courses|[string]|true|none||none|
|»» examCommittee|null|true|none||none|
|»» sessionYear|string|true|none||none|
|»» programType|string|true|none||none|
|» courseTeachers|[object]|true|none||none|
|»» _id|string|false|none||none|
|»» firstName|string|false|none||none|
|»» lastName|string|false|none||none|
|»» email|string|false|none||none|
|»» phoneNumber|string|false|none||none|
|»» designation|string|false|none||none|
|»» courses|[null]|false|none||none|
|»» __v|integer|false|none||none|

## GET getCourseBySemester

GET /api/courses/semesters/67225e922aa1c8c9c3b536ed

> Response Examples

```json
[
  {
    "_id": "67225f5b2aa1c8c9c3b536f4",
    "courseCode": "CSE109",
    "courseName": "Structured Programming Language",
    "courseCredit": 3,
    "courseType": "Thoery",
    "contactHours": 45,
    "expectedNoOfClasses": 15,
    "expectedNoOfTutorials": 5,
    "noOfClassesTaken": 0,
    "noOfTutorialsTaken": 0,
    "semester": "67225e922aa1c8c9c3b536ed",
    "courseTeachers": [
      {
        "_id": "67226b632aa1c8c9c3b53703",
        "firstName": "Dr. Md. Golam",
        "lastName": "Moazzem",
        "email": "golammoazzem@example.com",
        "phoneNumber": "444-444-4444",
        "designation": "Professor",
        "courses": [
          null
        ],
        "__v": 1
      }
    ]
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|false|none||none|
|» courseCode|string|false|none||none|
|» courseName|string|false|none||none|
|» courseCredit|integer|false|none||none|
|» courseType|string|false|none||none|
|» contactHours|integer|false|none||none|
|» expectedNoOfClasses|integer|false|none||none|
|» expectedNoOfTutorials|integer|false|none||none|
|» noOfClassesTaken|integer|false|none||none|
|» noOfTutorialsTaken|integer|false|none||none|
|» semester|string|false|none||none|
|» courseTeachers|[object]|false|none||none|
|»» _id|string|false|none||none|
|»» firstName|string|false|none||none|
|»» lastName|string|false|none||none|
|»» email|string|false|none||none|
|»» phoneNumber|string|false|none||none|
|»» designation|string|false|none||none|
|»» courses|[null]|false|none||none|
|»» __v|integer|false|none||none|

# Teacher

## GET getAllTeachers

GET /api/teachers/

> Response Examples

```json
[
  {
    "_id": "672117f1945ebf69a9cd1937",
    "firstName": "Masum",
    "lastName": "Bhuiyan",
    "email": "bhuiyan@juniv.edu",
    "phoneNumber": "01521102756",
    "designation": "Lecturer",
    "courses": []
  },
  {
    "_id": "67252657d611aef3369b7e93",
    "firstName": "Abrar",
    "lastName": "Hameem",
    "email": "hameem@juniv.edu",
    "phoneNumber": "01821102756",
    "designation": "Lecturer",
    "courses": []
  },
  {
    "_id": "67253e32d611aef3369b7ea0",
    "firstName": "Mushfique",
    "lastName": "Anwar",
    "email": "mushfiq@juniv.edu",
    "phoneNumber": "01521102756",
    "designation": "Professor",
    "courses": []
  },
  {
    "_id": "67253e54d611aef3369b7ea1",
    "firstName": "Bulbul",
    "lastName": "Ahammad",
    "email": "bulbul@juniv.edu",
    "phoneNumber": "01521102756",
    "designation": "Associate Professor",
    "courses": []
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» firstName|string|true|none||none|
|» lastName|string|true|none||none|
|» email|string|true|none||none|
|» phoneNumber|string|true|none||none|
|» designation|string|true|none||none|
|» courses|[string]|true|none||none|

## PUT updateTeacher

PUT /api/teachers/67226b632aa1c8c9c3b53700

> Response Examples

```json
{
  "message": "Teacher updated successfully",
  "teacher": {
    "_id": "67226b632aa1c8c9c3b53700",
    "firstName": "Dr. Jugal",
    "lastName": "Krishna Das",
    "email": "jugal@example.com",
    "phoneNumber": "123-456-7890",
    "designation": "Professor",
    "courses": [
      null
    ],
    "__v": 1
  }
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» message|string|true|none||none|
|» teacher|object|true|none||none|
|»» _id|string|true|none||none|
|»» firstName|string|true|none||none|
|»» lastName|string|true|none||none|
|»» email|string|true|none||none|
|»» phoneNumber|string|true|none||none|
|»» designation|string|true|none||none|
|»» courses|[null]|true|none||none|
|»» __v|integer|true|none||none|

# Kanban Board

## POST createBoard

POST /api/kanban/add

> Body Parameters

```json
{
  "name": "Dummy Kanban",
  "description": "A Kanban Board to use for deleting",
  "course": "67250ec8558eb9003c29fd7a"
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|body|body|object| no |none|
|» name|body|string| yes |none|
|» description|body|string| yes |none|
|» course|body|string| yes |none|

> Response Examples

```json
{
  "name": "Dummy Kanban",
  "description": "A Kanban Board to use for deleting",
  "course": "67250ec8558eb9003c29fd7a",
  "_id": "67370d64cc6e50a6a642788e",
  "createdAt": "2024-11-15T08:59:16.766Z",
  "__v": 0
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|Inline|

### Responses Data Schema

HTTP Status Code **201**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» name|string|true|none||none|
|» description|string|true|none||none|
|» course|string|true|none||none|
|» _id|string|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|

## GET getAllBoards

GET /api/kanban/

> Response Examples

```json
[
  {
    "_id": "67226d9b90863f1442fc8053",
    "name": "Machine Learning Kanban",
    "description": "A Kanban Board to manage activities related to Machine Learning Course",
    "course": {
      "_id": "67226aff90863f1442fc8051",
      "courseCode": "CSE-457",
      "courseName": "Machine Learning",
      "courseCredit": 3,
      "courseType": "Theory",
      "contactHours": 39,
      "courseTeachers": [],
      "__v": 0
    },
    "createdAt": "2024-10-30T17:32:11.587Z",
    "__v": 0
  },
  {
    "_id": "6724f57c79cd1dfd50948b71",
    "name": "Software Engineering Kanban",
    "description": "A Kanban Board to manage activities related to Software Engineering Course",
    "course": {
      "_id": "6724f55179cd1dfd50948b6f",
      "courseCode": "CSE-403",
      "courseName": "Software Engineering",
      "courseCredit": 3,
      "courseType": "Theory",
      "contactHours": 39,
      "courseTeachers": [],
      "__v": 0
    },
    "createdAt": "2024-11-01T15:36:28.370Z",
    "__v": 0
  },
  {
    "_id": "67260781a3df0dd09d3add7c",
    "name": "Dummy Kanban",
    "description": "A Kanban Board to use for deleting",
    "course": {
      "_id": "67250ec8558eb9003c29fd7a",
      "courseCode": "CSE-401",
      "courseName": "Theory of Computation and Compiler Design",
      "courseCredit": 3,
      "courseType": "Theory",
      "contactHours": 39,
      "courseTeachers": [],
      "__v": 0
    },
    "createdAt": "2024-11-02T11:05:37.714Z",
    "__v": 0
  },
  {
    "_id": "672a460b8e44704e55f09abd",
    "name": "Test Kanban Board",
    "course": {
      "courseTeachers": [],
      "_id": "6721df49ae60c25923f10a95",
      "name": "Software Engineering",
      "description": "Intro to SE",
      "__v": 0
    },
    "createdAt": "2024-11-05T16:21:31.405Z",
    "__v": 0
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» name|string|true|none||none|
|» description|string|true|none||none|
|» course|object|true|none||none|
|»» _id|string|true|none||none|
|»» courseCode|string|false|none||none|
|»» courseName|string|false|none||none|
|»» courseCredit|integer|false|none||none|
|»» courseType|string|false|none||none|
|»» contactHours|integer|false|none||none|
|»» courseTeachers|[string]|true|none||none|
|»» __v|integer|true|none||none|
|»» name|string|true|none||none|
|»» description|string|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|

## GET getBoardById

GET /api/kanban/{id}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|id|path|string| yes |none|

> Response Examples

```json
{
  "_id": "6724f57c79cd1dfd50948b71",
  "name": "Software Engineering Kanban",
  "description": "A Kanban Board to manage activities related to Software Engineering Course",
  "course": {
    "_id": "6724f55179cd1dfd50948b6f",
    "courseCode": "CSE-403",
    "courseName": "Software Engineering",
    "courseCredit": 3,
    "courseType": "Theory",
    "contactHours": 39,
    "courseTeachers": [],
    "__v": 0
  },
  "createdAt": "2024-11-01T15:36:28.370Z",
  "__v": 0
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» name|string|true|none||none|
|» description|string|true|none||none|
|» course|object|true|none||none|
|»» _id|string|true|none||none|
|»» courseCode|string|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCredit|integer|true|none||none|
|»» courseType|string|true|none||none|
|»» contactHours|integer|true|none||none|
|»» courseTeachers|[string]|true|none||none|
|»» __v|integer|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|

## GET getBoardByCourseId

GET /api/kanban/course/{courseId}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|string| yes |none|

> Response Examples

```json
{
  "_id": "67226d9b90863f1442fc8053",
  "name": "Machine Learning Kanban",
  "description": "A Kanban Board to manage activities related to Machine Learning Course",
  "course": {
    "_id": "67226aff90863f1442fc8051",
    "courseCode": "CSE-457",
    "courseName": "Machine Learning",
    "courseCredit": 3,
    "courseType": "Theory",
    "contactHours": 39,
    "courseTeachers": [],
    "__v": 0
  },
  "createdAt": "2024-10-30T17:32:11.587Z",
  "__v": 0
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» name|string|true|none||none|
|» description|string|true|none||none|
|» course|object|true|none||none|
|»» _id|string|true|none||none|
|»» courseCode|string|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCredit|integer|true|none||none|
|»» courseType|string|true|none||none|
|»» contactHours|integer|true|none||none|
|»» courseTeachers|[string]|true|none||none|
|»» __v|integer|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|

## PUT updateBoard

PUT /api/kanban/update/{id}

> Body Parameters

```json
{
  "name": "Kanban for Testing"
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|id|path|string| yes |none|
|body|body|object| no |none|
|» name|body|string| yes |none|

> Response Examples

```json
{
  "_id": "67370d64cc6e50a6a642788e",
  "name": "Kanban for Testing",
  "description": "A Kanban Board to use for deleting",
  "course": "67250ec8558eb9003c29fd7a",
  "createdAt": "2024-11-15T08:59:16.766Z",
  "__v": 0
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» name|string|true|none||none|
|» description|string|true|none||none|
|» course|string|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|

## DELETE deleteBoard

DELETE /api/kanban/delete/{id}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|id|path|string| yes |none|

> Response Examples

```json
{
  "message": "Kanban board deleted"
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» message|string|true|none||none|

# Task

## POST createTask

POST /api/tasks/add

> Body Parameters

```json
{
  "title": "Prepare Students' Requirement List",
  "description": "Prepare a list of things that the students need",
  "category": "Others",
  "priority": "yellow",
  "deadline": "2024-11-12T23:59:00Z",
  "status": "doing",
  "kanbanBoardId": "6724f57c79cd1dfd50948b71"
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|body|body|object| no |none|
|» title|body|string| yes |none|
|» description|body|string| yes |none|
|» category|body|string| yes |none|
|» priority|body|string| yes |none|
|» deadline|body|string| yes |none|
|» status|body|string| yes |none|
|» kanbanBoardId|body|string| yes |none|

> Response Examples

```json
{
  "title": "Prepare Students' Requirement List",
  "description": "Prepare a list of things that the students need",
  "category": "Others",
  "priority": "yellow",
  "deadline": "2024-11-12T23:59:00.000Z",
  "status": "doing",
  "kanbanBoardId": "6724f57c79cd1dfd50948b71",
  "_id": "67371f3e8288669c855e154a",
  "createdAt": "2024-11-15T10:15:26.735Z",
  "__v": 0
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|Inline|

### Responses Data Schema

HTTP Status Code **201**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» title|string|true|none||none|
|» description|string|true|none||none|
|» category|string|true|none||none|
|» priority|string|true|none||none|
|» deadline|string|true|none||none|
|» status|string|true|none||none|
|» kanbanBoardId|string|true|none||none|
|» _id|string|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|

## GET getTasksByBoardAndStatus

GET /api/tasks/board/{kanbanBoardId}/status/{status}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|kanbanBoardId|path|string| yes |none|
|status|path|string| yes |none|

> Response Examples

```json
[
  {
    "_id": "6734d83a1c76e62c6d60287e",
    "title": "Design Model Architecture",
    "description": "A neural network architecture for research purpose",
    "category": "Others",
    "priority": "orange",
    "deadline": "2024-11-20T23:59:00.000Z",
    "status": "todo",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-13T16:47:54.785Z",
    "__v": 0
  },
  {
    "_id": "6734d8d31c76e62c6d602881",
    "title": "Class 3",
    "description": "Pandas Basics",
    "category": "Class",
    "priority": "orange",
    "deadline": "2024-11-25T23:59:00.000Z",
    "status": "todo",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-13T16:50:27.681Z",
    "__v": 0
  },
  {
    "_id": "6734d9251c76e62c6d602883",
    "title": "Tutorial 1",
    "description": "Introduction and Numpy Basics",
    "category": "Tutorial",
    "priority": "red",
    "deadline": "2024-11-18T23:59:00.000Z",
    "status": "todo",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-13T16:51:49.130Z",
    "__v": 0
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» title|string|true|none||none|
|» description|string|true|none||none|
|» category|string|true|none||none|
|» priority|string|true|none||none|
|» deadline|string|true|none||none|
|» status|string|true|none||none|
|» kanbanBoardId|string|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|

## PUT updateTask

PUT /api/tasks/update/{id}

> Body Parameters

```json
{
  "priority": "purple"
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|id|path|string| yes |none|
|body|body|object| no |none|
|» priority|body|string| yes |none|

> Response Examples

```json
{
  "_id": "6725041c519e0866ebe1e93f",
  "title": "Task for Kanban",
  "category": "Class",
  "priority": "purple",
  "status": "todo",
  "kanbanBoardId": "6724f55179cd1dfd50948b6f",
  "createdAt": "2024-11-01T16:38:52.722Z",
  "__v": 0
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» title|string|true|none||none|
|» category|string|true|none||none|
|» priority|string|true|none||none|
|» status|string|true|none||none|
|» kanbanBoardId|string|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|

## GET getTaskByBoard

GET /api/tasks/board/{kanbanBoardId}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|kanbanBoardId|path|string| yes |none|

> Response Examples

```json
[
  {
    "_id": "67226f5090863f1442fc8055",
    "title": "Class 1",
    "description": "Introduction to Machine Learning",
    "priority": "red",
    "deadline": "2024-11-05T10:00:00.000Z",
    "status": "done",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-10-30T17:39:28.690Z",
    "__v": 0,
    "category": "Class"
  },
  {
    "_id": "6724f5fc79cd1dfd50948b73",
    "title": "Class 2",
    "description": "Numpy Basics",
    "category": "Class",
    "priority": "red",
    "deadline": "2024-11-10T10:00:00.000Z",
    "status": "done",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-01T15:38:36.990Z",
    "__v": 0
  },
  {
    "_id": "6724f68979cd1dfd50948b75",
    "title": "Prepare Lecture Slide of Class 2",
    "description": "Topics related to numpy basics",
    "category": "Others",
    "priority": "red",
    "deadline": "2024-11-09T23:59:00.000Z",
    "status": "done",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-01T15:40:57.504Z",
    "__v": 0
  },
  {
    "_id": "6724f71d79cd1dfd50948b77",
    "title": "Explore Research Papers",
    "description": "Explore some research papers for setting examples",
    "category": "Others",
    "priority": "orange",
    "deadline": "2024-11-07T23:59:00.000Z",
    "status": "done",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-01T15:43:25.102Z",
    "__v": 0
  },
  {
    "_id": "6734d83a1c76e62c6d60287e",
    "title": "Design Model Architecture",
    "description": "A neural network architecture for research purpose",
    "category": "Others",
    "priority": "orange",
    "deadline": "2024-11-20T23:59:00.000Z",
    "status": "todo",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-13T16:47:54.785Z",
    "__v": 0
  },
  {
    "_id": "6734d8d31c76e62c6d602881",
    "title": "Class 3",
    "description": "Pandas Basics",
    "category": "Class",
    "priority": "orange",
    "deadline": "2024-11-25T23:59:00.000Z",
    "status": "todo",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-13T16:50:27.681Z",
    "__v": 0
  },
  {
    "_id": "6734d9251c76e62c6d602883",
    "title": "Tutorial 1",
    "description": "Introduction and Numpy Basics",
    "category": "Tutorial",
    "priority": "red",
    "deadline": "2024-11-18T23:59:00.000Z",
    "status": "todo",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-13T16:51:49.130Z",
    "__v": 0
  },
  {
    "_id": "6734d98c1c76e62c6d602885",
    "title": "Prepare Meeting Report",
    "description": "Prepare report for next department meeting",
    "category": "Others",
    "priority": "yellow",
    "deadline": "2024-11-13T23:59:00.000Z",
    "status": "doing",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-13T16:53:32.882Z",
    "__v": 0
  },
  {
    "_id": "6734da334d565375ff43b1a5",
    "title": "Prepare Students' Requirement List",
    "description": "Prepare a list of things that the students need",
    "category": "Others",
    "priority": "purple",
    "deadline": "2024-11-12T23:59:00.000Z",
    "status": "doing",
    "kanbanBoardId": "67226d9b90863f1442fc8053",
    "createdAt": "2024-11-13T16:56:19.790Z",
    "__v": 0
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» title|string|true|none||none|
|» description|string|true|none||none|
|» priority|string|true|none||none|
|» deadline|string|true|none||none|
|» status|string|true|none||none|
|» kanbanBoardId|string|true|none||none|
|» createdAt|string|true|none||none|
|» __v|integer|true|none||none|
|» category|string|true|none||none|

## DELETE deleteTask

DELETE /api/tasks/delete/{id}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|id|path|string| yes |none|

> Response Examples

```json
{
  "message": "Task deleted"
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» message|string|true|none||none|

# Workflow

## POST generateSuggestions

POST /api/generate-workflow/board/{kanbanBoardId}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|kanbanBoardId|path|string| yes |none|

> Response Examples

```json
"{\"response\":\"Based\",\"done\":false}\n{\"response\":\" on\",\"done\":false}\n{\"response\":\" the\",\"done\":false}\n{\"response\":\" given\",\"done\":false}\n{\"response\":\" tasks\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" deadlines\",\"done\":false}\n{\"response\":\",\",\"done\":false}\n{\"response\":\" I\",\"done\":false}\n{\"response\":\"'ve\",\"done\":false}\n{\"response\":\" analyzed\",\"done\":false}\n{\"response\":\" the\",\"done\":false}\n{\"response\":\" situation\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" provided\",\"done\":false}\n{\"response\":\" a\",\"done\":false}\n{\"response\":\" suggested\",\"done\":false}\n{\"response\":\" plan\",\"done\":false}\n{\"response\":\" to\",\"done\":false}\n{\"response\":\" complete\",\"done\":false}\n{\"response\":\" the\",\"done\":false}\n{\"response\":\" tasks\",\"done\":false}\n{\"response\":\" on\",\"done\":false}\n{\"response\":\" time\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" with\",\"done\":false}\n{\"response\":\" minimum\",\"done\":false}\n{\"response\":\" delay\",\"done\":false}\n{\"response\":\".\\n\\n\",\"done\":false}\n{\"response\":\"**\",\"done\":false}\n{\"response\":\"Immediate\",\"done\":false}\n{\"response\":\" Tasks\",\"done\":false}\n{\"response\":\" (\",\"done\":false}\n{\"response\":\"High\",\"done\":false}\n{\"response\":\" Priority\",\"done\":false}\n{\"response\":\"):\",\"done\":false}\n{\"response\":\"**\\n\\n\",\"done\":false}\n{\"response\":\"1\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Prepare\",\"done\":false}\n{\"response\":\" Meeting\",\"done\":false}\n{\"response\":\" Report\",\"done\":false}\n{\"response\":\"\\n\",\"done\":false}\n{\"response\":\"2\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Prepare\",\"done\":false}\n{\"response\":\" Students\",\"done\":false}\n{\"response\":\"'\",\"done\":false}\n{\"response\":\" Requirement\",\"done\":false}\n{\"response\":\" List\",\"done\":false}\n{\"response\":\"\\n\\n\",\"done\":false}\n{\"response\":\"These\",\"done\":false}\n{\"response\":\" two\",\"done\":false}\n{\"response\":\" tasks\",\"done\":false}\n{\"response\":\" have\",\"done\":false}\n{\"response\":\" high\",\"done\":false}\n{\"response\":\" priority\",\"done\":false}\n{\"response\":\" (\",\"done\":false}\n{\"response\":\"yellow\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" purple\",\"done\":false}\n{\"response\":\" respectively\",\"done\":false}\n{\"response\":\")\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" are\",\"done\":false}\n{\"response\":\" already\",\"done\":false}\n{\"response\":\" in\",\"done\":false}\n{\"response\":\" progress\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Comple\",\"done\":false}\n{\"response\":\"ting\",\"done\":false}\n{\"response\":\" them\",\"done\":false}\n{\"response\":\" immediately\",\"done\":false}\n{\"response\":\" will\",\"done\":false}\n{\"response\":\" help\",\"done\":false}\n{\"response\":\" avoid\",\"done\":false}\n{\"response\":\" any\",\"done\":false}\n{\"response\":\" last\",\"done\":false}\n{\"response\":\"-minute\",\"done\":false}\n{\"response\":\" rush\",\"done\":false}\n{\"response\":\".\\n\\n\",\"done\":false}\n{\"response\":\"**\",\"done\":false}\n{\"response\":\"Medium\",\"done\":false}\n{\"response\":\" Priority\",\"done\":false}\n{\"response\":\" Tasks\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"**\\n\\n\",\"done\":false}\n{\"response\":\"1\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Design\",\"done\":false}\n{\"response\":\" Model\",\"done\":false}\n{\"response\":\" Architecture\",\"done\":false}\n{\"response\":\"\\n\\n\",\"done\":false}\n{\"response\":\"This\",\"done\":false}\n{\"response\":\" task\",\"done\":false}\n{\"response\":\" has\",\"done\":false}\n{\"response\":\" medium\",\"done\":false}\n{\"response\":\" priority\",\"done\":false}\n{\"response\":\" (\",\"done\":false}\n{\"response\":\"orange\",\"done\":false}\n{\"response\":\")\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" is\",\"done\":false}\n{\"response\":\" due\",\"done\":false}\n{\"response\":\" on\",\"done\":false}\n{\"response\":\" November\",\"done\":false}\n{\"response\":\" \",\"done\":false}\n{\"response\":\"20\",\"done\":false}\n{\"response\":\"th\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Since\",\"done\":false}\n{\"response\":\" it\",\"done\":false}\n{\"response\":\"'s\",\"done\":false}\n{\"response\":\" not\",\"done\":false}\n{\"response\":\" urgent\",\"done\":false}\n{\"response\":\",\",\"done\":false}\n{\"response\":\" I\",\"done\":false}\n{\"response\":\" recommend\",\"done\":false}\n{\"response\":\" completing\",\"done\":false}\n{\"response\":\" it\",\"done\":false}\n{\"response\":\" as\",\"done\":false}\n{\"response\":\" soon\",\"done\":false}\n{\"response\":\" as\",\"done\":false}\n{\"response\":\" possible\",\"done\":false}\n{\"response\":\" to\",\"done\":false}\n{\"response\":\" ensure\",\"done\":false}\n{\"response\":\" timely\",\"done\":false}\n{\"response\":\" completion\",\"done\":false}\n{\"response\":\".\\n\\n\",\"done\":false}\n{\"response\":\"**\",\"done\":false}\n{\"response\":\"Low\",\"done\":false}\n{\"response\":\" Priority\",\"done\":false}\n{\"response\":\" Task\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"**\\n\\n\",\"done\":false}\n{\"response\":\"1\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Class\",\"done\":false}\n{\"response\":\" \",\"done\":false}\n{\"response\":\"3\",\"done\":false}\n{\"response\":\"\\n\\n\",\"done\":false}\n{\"response\":\"This\",\"done\":false}\n{\"response\":\" task\",\"done\":false}\n{\"response\":\" has\",\"done\":false}\n{\"response\":\" low\",\"done\":false}\n{\"response\":\" priority\",\"done\":false}\n{\"response\":\" (\",\"done\":false}\n{\"response\":\"orange\",\"done\":false}\n{\"response\":\")\",\"done\":false}\n{\"response\":\" but\",\"done\":false}\n{\"response\":\" is\",\"done\":false}\n{\"response\":\" due\",\"done\":false}\n{\"response\":\" on\",\"done\":false}\n{\"response\":\" November\",\"done\":false}\n{\"response\":\" \",\"done\":false}\n{\"response\":\"25\",\"done\":false}\n{\"response\":\"th\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" While\",\"done\":false}\n{\"response\":\" it\",\"done\":false}\n{\"response\":\"'s\",\"done\":false}\n{\"response\":\" not\",\"done\":false}\n{\"response\":\" critical\",\"done\":false}\n{\"response\":\",\",\"done\":false}\n{\"response\":\" it\",\"done\":false}\n{\"response\":\"'s\",\"done\":false}\n{\"response\":\" still\",\"done\":false}\n{\"response\":\" important\",\"done\":false}\n{\"response\":\" to\",\"done\":false}\n{\"response\":\" complete\",\"done\":false}\n{\"response\":\" it\",\"done\":false}\n{\"response\":\" before\",\"done\":false}\n{\"response\":\" the\",\"done\":false}\n{\"response\":\" deadline\",\"done\":false}\n{\"response\":\".\\n\\n\",\"done\":false}\n{\"response\":\"**\",\"done\":false}\n{\"response\":\"Task\",\"done\":false}\n{\"response\":\" Completion\",\"done\":false}\n{\"response\":\" Plan\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"**\\n\\n\",\"done\":false}\n{\"response\":\"To\",\"done\":false}\n{\"response\":\" avoid\",\"done\":false}\n{\"response\":\" missing\",\"done\":false}\n{\"response\":\" deadlines\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" minimize\",\"done\":false}\n{\"response\":\" delays\",\"done\":false}\n{\"response\":\":\\n\\n\",\"done\":false}\n{\"response\":\"1\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Focus\",\"done\":false}\n{\"response\":\" on\",\"done\":false}\n{\"response\":\" completing\",\"done\":false}\n{\"response\":\" tasks\",\"done\":false}\n{\"response\":\" with\",\"done\":false}\n{\"response\":\" high\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" medium\",\"done\":false}\n{\"response\":\" priorities\",\"done\":false}\n{\"response\":\" first\",\"done\":false}\n{\"response\":\".\\n\",\"done\":false}\n{\"response\":\"2\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Allocate\",\"done\":false}\n{\"response\":\" time\",\"done\":false}\n{\"response\":\" for\",\"done\":false}\n{\"response\":\" each\",\"done\":false}\n{\"response\":\" task\",\"done\":false}\n{\"response\":\" based\",\"done\":false}\n{\"response\":\" on\",\"done\":false}\n{\"response\":\" its\",\"done\":false}\n{\"response\":\" priority\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" deadline\",\"done\":false}\n{\"response\":\".\\n\",\"done\":false}\n{\"response\":\"3\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Break\",\"done\":false}\n{\"response\":\" down\",\"done\":false}\n{\"response\":\" larger\",\"done\":false}\n{\"response\":\" tasks\",\"done\":false}\n{\"response\":\" into\",\"done\":false}\n{\"response\":\" smaller\",\"done\":false}\n{\"response\":\",\",\"done\":false}\n{\"response\":\" manageable\",\"done\":false}\n{\"response\":\" chunks\",\"done\":false}\n{\"response\":\" to\",\"done\":false}\n{\"response\":\" maintain\",\"done\":false}\n{\"response\":\" progress\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" avoid\",\"done\":false}\n{\"response\":\" procrast\",\"done\":false}\n{\"response\":\"ination\",\"done\":false}\n{\"response\":\".\\n\",\"done\":false}\n{\"response\":\"4\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\" Regular\",\"done\":false}\n{\"response\":\"ly\",\"done\":false}\n{\"response\":\" review\",\"done\":false}\n{\"response\":\" task\",\"done\":false}\n{\"response\":\" status\",\"done\":false}\n{\"response\":\" and\",\"done\":false}\n{\"response\":\" adjust\",\"done\":false}\n{\"response\":\" the\",\"done\":false}\n{\"response\":\" plan\",\"done\":false}\n{\"response\":\" as\",\"done\":false}\n{\"response\":\" needed\",\"done\":false}\n{\"response\":\".\\n\\n\",\"done\":false}\n{\"response\":\"**\",\"done\":false}\n{\"response\":\"Example\",\"done\":false}\n{\"response\":\" Task\",\"done\":false}\n{\"response\":\" Schedule\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"**\\n\\n\",\"done\":false}\n{\"response\":\"|\",\"done\":false}\n{\"response\":\" Task\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" Deadline\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" Priority\",\"done\":false}\n{\"response\":\" |\\n\",\"done\":false}\n{\"response\":\"|\",\"done\":false}\n{\"response\":\" ---\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" ---\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" ---\",\"done\":false}\n{\"response\":\" |\\n\",\"done\":false}\n{\"response\":\"|\",\"done\":false}\n{\"response\":\" Prepare\",\"done\":false}\n{\"response\":\" Meeting\",\"done\":false}\n{\"response\":\" Report\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" \",\"done\":false}\n{\"response\":\"202\",\"done\":false}\n{\"response\":\"4\",\"done\":false}\n{\"response\":\"-\",\"done\":false}\n{\"response\":\"11\",\"done\":false}\n{\"response\":\"-\",\"done\":false}\n{\"response\":\"13\",\"done\":false}\n{\"response\":\"T\",\"done\":false}\n{\"response\":\"23\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"59\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"00\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\"000\",\"done\":false}\n{\"response\":\"Z\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" Yellow\",\"done\":false}\n{\"response\":\" (\",\"done\":false}\n{\"response\":\"Moder\",\"done\":false}\n{\"response\":\"ate\",\"done\":false}\n{\"response\":\")\",\"done\":false}\n{\"response\":\" |\\n\",\"done\":false}\n{\"response\":\"|\",\"done\":false}\n{\"response\":\" Prepare\",\"done\":false}\n{\"response\":\" Students\",\"done\":false}\n{\"response\":\"'\",\"done\":false}\n{\"response\":\" Requirement\",\"done\":false}\n{\"response\":\" List\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" \",\"done\":false}\n{\"response\":\"202\",\"done\":false}\n{\"response\":\"4\",\"done\":false}\n{\"response\":\"-\",\"done\":false}\n{\"response\":\"11\",\"done\":false}\n{\"response\":\"-\",\"done\":false}\n{\"response\":\"12\",\"done\":false}\n{\"response\":\"T\",\"done\":false}\n{\"response\":\"23\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"59\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"00\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\"000\",\"done\":false}\n{\"response\":\"Z\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" Purple\",\"done\":false}\n{\"response\":\" (\",\"done\":false}\n{\"response\":\"Info\",\"done\":false}\n{\"response\":\")\",\"done\":false}\n{\"response\":\" |\\n\",\"done\":false}\n{\"response\":\"|\",\"done\":false}\n{\"response\":\" Design\",\"done\":false}\n{\"response\":\" Model\",\"done\":false}\n{\"response\":\" Architecture\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" \",\"done\":false}\n{\"response\":\"202\",\"done\":false}\n{\"response\":\"4\",\"done\":false}\n{\"response\":\"-\",\"done\":false}\n{\"response\":\"11\",\"done\":false}\n{\"response\":\"-\",\"done\":false}\n{\"response\":\"20\",\"done\":false}\n{\"response\":\"T\",\"done\":false}\n{\"response\":\"23\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"59\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"00\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\"000\",\"done\":false}\n{\"response\":\"Z\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" Orange\",\"done\":false}\n{\"response\":\" (\",\"done\":false}\n{\"response\":\"Important\",\"done\":false}\n{\"response\":\")\",\"done\":false}\n{\"response\":\" |\\n\",\"done\":false}\n{\"response\":\"|\",\"done\":false}\n{\"response\":\" Class\",\"done\":false}\n{\"response\":\" \",\"done\":false}\n{\"response\":\"3\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" \",\"done\":false}\n{\"response\":\"202\",\"done\":false}\n{\"response\":\"4\",\"done\":false}\n{\"response\":\"-\",\"done\":false}\n{\"response\":\"11\",\"done\":false}\n{\"response\":\"-\",\"done\":false}\n{\"response\":\"25\",\"done\":false}\n{\"response\":\"T\",\"done\":false}\n{\"response\":\"23\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"59\",\"done\":false}\n{\"response\":\":\",\"done\":false}\n{\"response\":\"00\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\"000\",\"done\":false}\n{\"response\":\"Z\",\"done\":false}\n{\"response\":\" |\",\"done\":false}\n{\"response\":\" Orange\",\"done\":false}\n{\"response\":\" (\",\"done\":false}\n{\"response\":\"Important\",\"done\":false}\n{\"response\":\")\",\"done\":false}\n{\"response\":\" |\\n\\n\",\"done\":false}\n{\"response\":\"By\",\"done\":false}\n{\"response\":\" following\",\"done\":false}\n{\"response\":\" this\",\"done\":false}\n{\"response\":\" plan\",\"done\":false}\n{\"response\":\",\",\"done\":false}\n{\"response\":\" you\",\"done\":false}\n{\"response\":\" should\",\"done\":false}\n{\"response\":\" be\",\"done\":false}\n{\"response\":\" able\",\"done\":false}\n{\"response\":\" to\",\"done\":false}\n{\"response\":\" complete\",\"done\":false}\n{\"response\":\" all\",\"done\":false}\n{\"response\":\" tasks\",\"done\":false}\n{\"response\":\" on\",\"done\":false}\n{\"response\":\" time\",\"done\":false}\n{\"response\":\" or\",\"done\":false}\n{\"response\":\" with\",\"done\":false}\n{\"response\":\" minimal\",\"done\":false}\n{\"response\":\" delay\",\"done\":false}\n{\"response\":\".\",\"done\":false}\n{\"response\":\"\",\"done\":true}\n"
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

# Semester

## GET getAllSemesters

GET /api/semesters/

> Response Examples

```json
[
  {
    "_id": "6728673beb3acbddb1573bc9",
    "semesterTitle": "BSc 3rd Year 1st Semester",
    "semesterYear": 2024,
    "semesterNo": 1,
    "courses": [
      {
        "_id": "64b8f1f8d26b5b00234f897e",
        "courseCode": "CS101",
        "courseName": "Introduction to Computer Science",
        "courseCredit": 3,
        "courseType": "Core",
        "contactHours": 40,
        "expectedNoOfClasses": 30,
        "expectedNoOfTutorials": 10,
        "noOfClassesTaken": 20,
        "noOfTutorialsTaken": 5,
        "courseTeachers": [
          "64b8f208d26b5b00234f897f",
          "64b8f20cd26b5b00234f8980"
        ]
      },
      {
        "_id": "64b8f210d26b5b00234f8981",
        "courseCode": "CS102",
        "courseName": "Data Structures",
        "courseCredit": 3,
        "courseType": "Core",
        "contactHours": 45,
        "expectedNoOfClasses": 35,
        "expectedNoOfTutorials": 12,
        "noOfClassesTaken": 25,
        "noOfTutorialsTaken": 8,
        "courseTeachers": [
          "64b8f218d26b5b00234f8982"
        ]
      },
      {
        "_id": "64b8f21cd26b5b00234f8983",
        "courseCode": "CS103",
        "courseName": "Database Systems",
        "courseCredit": 4,
        "courseType": "Core",
        "contactHours": 50,
        "expectedNoOfClasses": 40,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 30,
        "noOfTutorialsTaken": 10,
        "courseTeachers": [
          "64b8f220d26b5b00234f8984",
          "64b8f224d26b5b00234f8985"
        ]
      }
    ],
    "examCommittee": [
      {
        "_id": "67252657d611aef3369b7e93",
        "firstName": "Abrar",
        "lastName": "Hameem",
        "email": "hameem@juniv.edu",
        "phoneNumber": "01821102756",
        "designation": "Lecturer",
        "courses": []
      },
      {
        "_id": "672117f1945ebf69a9cd1937",
        "firstName": "Masum",
        "lastName": "Bhuiyan",
        "email": "bhuiyan@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Lecturer",
        "courses": []
      },
      {
        "_id": "67253e32d611aef3369b7ea0",
        "firstName": "Mushfique",
        "lastName": "Anwar",
        "email": "mushfiq@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Professor",
        "courses": []
      },
      {
        "_id": "67253e54d611aef3369b7ea1",
        "firstName": "Bulbul",
        "lastName": "Ahammad",
        "email": "bulbul@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Associate Professor",
        "courses": []
      },
      {
        "_id": "672117f1945ebf69a9cd1937",
        "firstName": "Masum",
        "lastName": "Bhuiyan",
        "email": "bhuiyan@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Lecturer",
        "courses": []
      },
      {
        "_id": "67253e32d611aef3369b7ea0",
        "firstName": "Mushfique",
        "lastName": "Anwar",
        "email": "mushfiq@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Professor",
        "courses": []
      },
      {
        "_id": "67253e54d611aef3369b7ea1",
        "firstName": "Bulbul",
        "lastName": "Ahammad",
        "email": "bulbul@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Associate Professor",
        "courses": []
      },
      {
        "_id": "672117f1945ebf69a9cd1937",
        "firstName": "Masum",
        "lastName": "Bhuiyan",
        "email": "bhuiyan@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Lecturer",
        "courses": []
      },
      {
        "_id": "67252657d611aef3369b7e93",
        "firstName": "Abrar",
        "lastName": "Hameem",
        "email": "hameem@juniv.edu",
        "phoneNumber": "01821102756",
        "designation": "Lecturer",
        "courses": []
      },
      {
        "_id": "67253e32d611aef3369b7ea0",
        "firstName": "Mushfique",
        "lastName": "Anwar",
        "email": "mushfiq@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Professor",
        "courses": []
      }
    ],
    "sessionYear": "2024-25",
    "programType": "Undergraduate"
  },
  {
    "_id": "67289cdaeb3acbddb1573bd3",
    "semesterTitle": "Bsc 4th Year 1st Semester",
    "semesterYear": 2023,
    "semesterNo": 7,
    "courses": [
      {
        "_id": "67289d58eb3acbddb1573bd6",
        "courseCode": "CS407",
        "courseName": "Wireless Networks",
        "courseCredit": 4,
        "courseType": "Theory",
        "contactHours": 50,
        "expectedNoOfClasses": 40,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 35,
        "noOfTutorialsTaken": 8,
        "courseTeachers": [
          "64b8f220d26b5b00234f8984",
          "64b8f224d26b5b00234f8985"
        ]
      },
      {
        "_id": "67289d30eb3acbddb1573bd5",
        "courseCode": "CS403",
        "courseName": "Software Engineering",
        "courseCredit": 4,
        "courseType": "Theory",
        "contactHours": 50,
        "expectedNoOfClasses": 40,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 20,
        "noOfTutorialsTaken": 6,
        "courseTeachers": [
          "64b8f220d26b5b00234f8984",
          "64b8f224d26b5b00234f8985"
        ]
      }
    ],
    "examCommittee": [
      {
        "_id": "672117f1945ebf69a9cd1937",
        "firstName": "Masum",
        "lastName": "Bhuiyan",
        "email": "bhuiyan@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Lecturer",
        "courses": []
      },
      {
        "_id": "67253e32d611aef3369b7ea0",
        "firstName": "Mushfique",
        "lastName": "Anwar",
        "email": "mushfiq@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Professor",
        "courses": []
      },
      {
        "_id": "67253e54d611aef3369b7ea1",
        "firstName": "Bulbul",
        "lastName": "Ahammad",
        "email": "bulbul@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Associate Professor",
        "courses": []
      },
      {
        "_id": "672117f1945ebf69a9cd1937",
        "firstName": "Masum",
        "lastName": "Bhuiyan",
        "email": "bhuiyan@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Lecturer",
        "courses": []
      },
      {
        "_id": "67252657d611aef3369b7e93",
        "firstName": "Abrar",
        "lastName": "Hameem",
        "email": "hameem@juniv.edu",
        "phoneNumber": "01821102756",
        "designation": "Lecturer",
        "courses": []
      },
      {
        "_id": "67253e32d611aef3369b7ea0",
        "firstName": "Mushfique",
        "lastName": "Anwar",
        "email": "mushfiq@juniv.edu",
        "phoneNumber": "01521102756",
        "designation": "Professor",
        "courses": []
      }
    ],
    "sessionYear": "2024-25",
    "programType": "Undergraduate"
  },
  {
    "_id": "6728b1dcad7ab64072a2a27a",
    "semesterTitle": "BSc 2nd Year 1st Semester",
    "semesterYear": 2023,
    "semesterNo": 7,
    "courses": [
      {
        "_id": "6728b21fad7ab64072a2a27c",
        "courseCode": "CS207",
        "courseName": "Algorithms",
        "courseCredit": 4,
        "courseType": "Theory",
        "contactHours": 50,
        "expectedNoOfClasses": 40,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 10,
        "noOfTutorialsTaken": 3,
        "courseTeachers": [
          "64b8f220d26b5b00234f8984",
          "64b8f224d26b5b00234f8985"
        ]
      },
      {
        "_id": "6728b29dad7ab64072a2a281",
        "courseCode": "CS203",
        "courseName": "Electric Devices and Circuits",
        "courseCredit": 4,
        "courseType": "Theory",
        "contactHours": 50,
        "expectedNoOfClasses": 40,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 20,
        "noOfTutorialsTaken": 10,
        "courseTeachers": [
          "64b8f220d26b5b00234f8984",
          "64b8f224d26b5b00234f8985"
        ]
      }
    ],
    "examCommittee": [],
    "sessionYear": "2024-25",
    "programType": "Undergraduate"
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» semesterTitle|string|true|none||none|
|» semesterYear|integer|true|none||none|
|» semesterNo|integer|true|none||none|
|» courses|[object]|true|none||none|
|»» _id|string|true|none||none|
|»» courseCode|string|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCredit|integer|true|none||none|
|»» courseType|string|true|none||none|
|»» contactHours|integer|true|none||none|
|»» expectedNoOfClasses|integer|true|none||none|
|»» expectedNoOfTutorials|integer|true|none||none|
|»» noOfClassesTaken|integer|true|none||none|
|»» noOfTutorialsTaken|integer|true|none||none|
|»» courseTeachers|[string]|true|none||none|
|» examCommittee|[object]|true|none||none|
|»» _id|string|true|none||none|
|»» firstName|string|true|none||none|
|»» lastName|string|true|none||none|
|»» email|string|true|none||none|
|»» phoneNumber|string|true|none||none|
|»» designation|string|true|none||none|
|»» courses|[string]|true|none||none|
|» sessionYear|string|true|none||none|
|» programType|string|true|none||none|

## POST createSemester

POST /api/semesters/

> Body Parameters

```json
{
  "semesterTitle": "BSc 4th Year 1st Semester",
  "semesterYear": 2025,
  "semesterNo": 7,
  "courses": [
    "64b8f2a3d26b5b00234f8990",
    "64b8f2b7d26b5b00234f8995",
    "64b8f2c2d26b5b00234f8998"
  ],
  "examCommittee": [
    "67252657d611aef3369b7e93",
    "672117f1945ebf69a9cd1937",
    "67253e32d611aef3369b7ea0"
  ],
  "sessionYear": "2025-26",
  "programType": "Undergraduate"
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|body|body|object| no |none|
|» semesterTitle|body|string| yes |none|
|» semesterYear|body|integer| yes |none|
|» semesterNo|body|integer| yes |none|
|» courses|body|[string]| yes |none|
|» examCommittee|body|[string]| yes |none|
|» sessionYear|body|string| yes |none|
|» programType|body|string| yes |none|

> Response Examples

```json
{
  "message": "Semester created successfully",
  "semester": {
    "semesterTitle": "BSc 4th Year 1st Semester",
    "semesterYear": 2025,
    "semesterNo": 7,
    "courses": [
      "64b8f2a3d26b5b00234f8990",
      "64b8f2b7d26b5b00234f8995",
      "64b8f2c2d26b5b00234f8998"
    ],
    "examCommittee": [
      "67252657d611aef3369b7e93",
      "672117f1945ebf69a9cd1937",
      "67253e32d611aef3369b7ea0"
    ],
    "sessionYear": "2025-26",
    "programType": "Undergraduate",
    "_id": "6736f405805efe66618fba59",
    "__v": 0
  }
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|Inline|

### Responses Data Schema

HTTP Status Code **201**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» message|string|true|none||none|
|» semester|object|true|none||none|
|»» semesterTitle|string|true|none||none|
|»» semesterYear|integer|true|none||none|
|»» semesterNo|integer|true|none||none|
|»» courses|[string]|true|none||none|
|»» examCommittee|[string]|true|none||none|
|»» sessionYear|string|true|none||none|
|»» programType|string|true|none||none|
|»» _id|string|true|none||none|
|»» __v|integer|true|none||none|

## PUT updateSemester

PUT /api/semesters/updatedSemester/6728673beb3acbddb1573bc9

> Body Parameters

```json
{
  "_id": "6728673beb3acbddb1573bc9",
  "semesterTitle": "BSc 3rd Year 1st Semester",
  "semesterYear": 2000,
  "semesterNo": 1,
  "courses": [
    "64b8f1f8d26b5b00234f897e",
    "64b8f210d26b5b00234f8981",
    "64b8f21cd26b5b00234f8983"
  ],
  "examCommittee": [
    "67252657d611aef3369b7e93",
    "672117f1945ebf69a9cd1937",
    "67253e32d611aef3369b7ea0"
  ],
  "sessionYear": "2024-25",
  "programType": "Undergraduate"
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|body|body|object| no |none|
|» _id|body|string| yes |none|
|» semesterTitle|body|string| yes |none|
|» semesterYear|body|integer| yes |none|
|» semesterNo|body|integer| yes |none|
|» courses|body|[string]| yes |none|
|» examCommittee|body|[string]| yes |none|
|» sessionYear|body|string| yes |none|
|» programType|body|string| yes |none|

> Response Examples

```json
{
  "_id": "6728673beb3acbddb1573bc9",
  "semesterTitle": "BSc 3rd Year 1st Semester",
  "semesterYear": 2000,
  "semesterNo": 1,
  "courses": [
    "64b8f1f8d26b5b00234f897e",
    "64b8f210d26b5b00234f8981",
    "64b8f21cd26b5b00234f8983"
  ],
  "examCommittee": [
    "67252657d611aef3369b7e93",
    "672117f1945ebf69a9cd1937",
    "67253e32d611aef3369b7ea0"
  ],
  "sessionYear": "2024-25",
  "programType": "Undergraduate"
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» semesterTitle|string|true|none||none|
|» semesterYear|integer|true|none||none|
|» semesterNo|integer|true|none||none|
|» courses|[string]|true|none||none|
|» examCommittee|[string]|true|none||none|
|» sessionYear|string|true|none||none|
|» programType|string|true|none||none|

## PUT addExamCommittee

PUT /api/semesters/6728b1dcad7ab64072a2a27a/examCommittee

> Body Parameters

```json
{
  "teacherId": "67252657d611aef3369b7e93"
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|body|body|object| no |none|
|» teacherId|body|string| yes |none|

> Response Examples

```json
{
  "_id": "6728b1dcad7ab64072a2a27a",
  "semesterTitle": "BSc 2nd Year 1st Semester",
  "semesterYear": 2023,
  "semesterNo": 7,
  "courses": [
    "6728b21fad7ab64072a2a27c",
    "6728b29dad7ab64072a2a281"
  ],
  "examCommittee": [
    "67252657d611aef3369b7e93"
  ],
  "sessionYear": "2024-25",
  "programType": "Undergraduate"
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» semesterTitle|string|true|none||none|
|» semesterYear|integer|true|none||none|
|» semesterNo|integer|true|none||none|
|» courses|[string]|true|none||none|
|» examCommittee|[string]|true|none||none|
|» sessionYear|string|true|none||none|
|» programType|string|true|none||none|

# SemesterProgressTracking

## GET getSemesterProgress

GET /api/semester-progress-tracking/semester/67289cdaeb3acbddb1573bd3/progress

> Response Examples

```json
{
  "semesterTitle": "Bsc 4th Year 1st Semester",
  "progressData": [
    {
      "courseName": "Wireless Networks",
      "classProgress": "87.50",
      "tutorialProgress": "53.33",
      "totalProgress": "70.42",
      "noOfClassesTaken": 35,
      "noOfTutorialsTaken": 8
    },
    {
      "courseName": "Software Engineering",
      "classProgress": "50.00",
      "tutorialProgress": "40.00",
      "totalProgress": "45.00",
      "noOfClassesTaken": 20,
      "noOfTutorialsTaken": 6
    }
  ]
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» semesterTitle|string|true|none||none|
|» progressData|[object]|true|none||none|
|»» courseName|string|true|none||none|
|»» classProgress|string|true|none||none|
|»» tutorialProgress|string|true|none||none|
|»» totalProgress|string|true|none||none|
|»» noOfClassesTaken|integer|true|none||none|
|»» noOfTutorialsTaken|integer|true|none||none|

## GET getAllSemestersProgress

GET /api/semester-progress-tracking/semesters

> Response Examples

```json
[
  {
    "semesterTitle": "BSc 3rd Year 1st Semester",
    "totalProgress": "66.07"
  },
  {
    "semesterTitle": "Bsc 4th Year 1st Semester",
    "totalProgress": "57.71"
  },
  {
    "semesterTitle": "BSc 2nd Year 1st Semester",
    "totalProgress": "40.41"
  },
  {
    "semesterTitle": "BSc 4th Year 1st Semester",
    "totalProgress": "NaN"
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» semesterTitle|string|true|none||none|
|» totalProgress|string|true|none||none|

# PerformanceTrackingTeacher

## GET getTeacher

GET /api/performance/teacher

> Response Examples

```json
[
  {
    "courses": [],
    "_id": "6723233ed3057de94c25effc"
  },
  {
    "_id": "672323d2d3057de94c25effd",
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane.smith@example.com",
    "phoneNumber": "234-567-8901",
    "designation": "Associate Professor",
    "courses": [
      {
        "_id": "67250bc49bbd2266c76e7b62",
        "courseCode": "CS301",
        "courseName": "Operating Systems",
        "courseCredit": 3,
        "courseType": "Core",
        "contactHours": 3,
        "expectedNoOfClasses": 45,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 45,
        "noOfTutorialsTaken": 15,
        "semester": "672d2583b84a703a283a4ccd"
      }
    ]
  },
  {
    "_id": "6725b30b0f8e5f57c581bae7",
    "firstName": "Alice",
    "lastName": "Johnson",
    "email": "alicejohnson@example.com",
    "phoneNumber": "555-666-7777",
    "designation": "Lecturer",
    "courses": [
      {
        "_id": "67250bc49bbd2266c76e7b62",
        "courseCode": "CS301",
        "courseName": "Operating Systems",
        "courseCredit": 3,
        "courseType": "Core",
        "contactHours": 3,
        "expectedNoOfClasses": 45,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 45,
        "noOfTutorialsTaken": 15,
        "semester": "672d2583b84a703a283a4ccd"
      },
      {
        "_id": "6725b2370f8e5f57c581bae6",
        "courseCode": "CS201",
        "courseName": "Data Structures",
        "courseCredit": 4,
        "courseType": "Core",
        "contactHours": 4,
        "expectedNoOfClasses": 50,
        "expectedNoOfTutorials": 20,
        "noOfClassesTaken": 40,
        "noOfTutorialsTaken": 15
      }
    ]
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» courses|[object]|true|none||none|
|»» _id|string|true|none||none|
|»» courseCode|string|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCredit|integer|true|none||none|
|»» courseType|string|true|none||none|
|»» contactHours|integer|true|none||none|
|»» expectedNoOfClasses|integer|true|none||none|
|»» expectedNoOfTutorials|integer|true|none||none|
|»» noOfClassesTaken|integer|true|none||none|
|»» noOfTutorialsTaken|integer|true|none||none|
|»» semester|string|true|none||none|
|» _id|string|true|none||none|
|» firstName|string|true|none||none|
|» lastName|string|true|none||none|
|» email|string|true|none||none|
|» phoneNumber|string|true|none||none|
|» designation|string|true|none||none|

## GET getTeacherById

GET /api/performance/teacher/{id}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|id|path|string| yes |none|

> Response Examples

```json
{
  "_id": "672323d2d3057de94c25effd",
  "firstName": "Jane",
  "lastName": "Smith",
  "email": "jane.smith@example.com",
  "phoneNumber": "234-567-8901",
  "designation": "Associate Professor",
  "courses": [
    {
      "_id": "67250bc49bbd2266c76e7b62",
      "courseCode": "CS301",
      "courseName": "Operating Systems",
      "courseCredit": 3,
      "courseType": "Core",
      "contactHours": 3,
      "expectedNoOfClasses": 45,
      "expectedNoOfTutorials": 15,
      "noOfClassesTaken": 45,
      "noOfTutorialsTaken": 15,
      "semester": "672d2583b84a703a283a4ccd"
    }
  ]
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» firstName|string|true|none||none|
|» lastName|string|true|none||none|
|» email|string|true|none||none|
|» phoneNumber|string|true|none||none|
|» designation|string|true|none||none|
|» courses|[object]|true|none||none|
|»» _id|string|false|none||none|
|»» courseCode|string|false|none||none|
|»» courseName|string|false|none||none|
|»» courseCredit|integer|false|none||none|
|»» courseType|string|false|none||none|
|»» contactHours|integer|false|none||none|
|»» expectedNoOfClasses|integer|false|none||none|
|»» expectedNoOfTutorials|integer|false|none||none|
|»» noOfClassesTaken|integer|false|none||none|
|»» noOfTutorialsTaken|integer|false|none||none|
|»» semester|string|false|none||none|

## GET getTeacherCourse

GET /api/performance/teacherCourse/{id}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|id|path|string| yes |none|

> Response Examples

```json
[
  {
    "_id": "67250bc49bbd2266c76e7b62",
    "courseCode": "CS301",
    "courseName": "Operating Systems",
    "courseCredit": 3,
    "courseType": "Core",
    "contactHours": 3,
    "expectedNoOfClasses": 45,
    "expectedNoOfTutorials": 15,
    "noOfClassesTaken": 45,
    "noOfTutorialsTaken": 15,
    "semester": "672d2583b84a703a283a4ccd"
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|false|none||none|
|» courseCode|string|false|none||none|
|» courseName|string|false|none||none|
|» courseCredit|integer|false|none||none|
|» courseType|string|false|none||none|
|» contactHours|integer|false|none||none|
|» expectedNoOfClasses|integer|false|none||none|
|» expectedNoOfTutorials|integer|false|none||none|
|» noOfClassesTaken|integer|false|none||none|
|» noOfTutorialsTaken|integer|false|none||none|
|» semester|string|false|none||none|

# PerformanceTrackingChairman

## GET getSemesters

GET /api/performanceChairman/semesters

> Response Examples

```json
[
  {
    "_id": "672d2583b84a703a283a4ccd",
    "semesterTitle": "Spring 2023",
    "semesterYear": 2023,
    "semesterNo": 1,
    "courses": [
      "67250bc49bbd2266c76e7b62",
      "64f2b1a5c8574d334ae1d5c2"
    ],
    "examCommittee": [
      "672323d2d3057de94c25effd"
    ],
    "sessionYear": "2023-24",
    "programType": "Undergraduate"
  },
  {
    "_id": "672d2665b84a703a283a4cce",
    "semesterTitle": "Fall 2024",
    "semesterYear": 2024,
    "semesterNo": 2,
    "courses": [
      "67250bc49bbd2266c76e7b62",
      "6725b2370f8e5f57c581bae6"
    ],
    "sessionYear": "2023-24",
    "programType": "Graduate"
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» semesterTitle|string|true|none||none|
|» semesterYear|integer|true|none||none|
|» semesterNo|integer|true|none||none|
|» courses|[string]|true|none||none|
|» examCommittee|[string]|false|none||none|
|» sessionYear|string|true|none||none|
|» programType|string|true|none||none|

## GET getCoursesBySemester

GET /api/performanceChairman/semesters/{semesterId}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|semesterId|path|string| yes |none|

> Response Examples

```json
[
  {
    "_id": "67250bc49bbd2266c76e7b62",
    "courseCode": "CS301",
    "courseName": "Operating Systems",
    "courseCredit": 3,
    "courseType": "Core",
    "contactHours": 3,
    "expectedNoOfClasses": 45,
    "expectedNoOfTutorials": 15,
    "noOfClassesTaken": 45,
    "noOfTutorialsTaken": 15,
    "semester": "672d2583b84a703a283a4ccd"
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|false|none||none|
|» courseCode|string|false|none||none|
|» courseName|string|false|none||none|
|» courseCredit|integer|false|none||none|
|» courseType|string|false|none||none|
|» contactHours|integer|false|none||none|
|» expectedNoOfClasses|integer|false|none||none|
|» expectedNoOfTutorials|integer|false|none||none|
|» noOfClassesTaken|integer|false|none||none|
|» noOfTutorialsTaken|integer|false|none||none|
|» semester|string|false|none||none|

## GET getAllTeacher

GET /api/performanceChairman/teachers

> Response Examples

```json
[
  {
    "courses": [],
    "_id": "6723233ed3057de94c25effc"
  },
  {
    "_id": "672323d2d3057de94c25effd",
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane.smith@example.com",
    "phoneNumber": "234-567-8901",
    "designation": "Associate Professor",
    "courses": [
      {
        "_id": "67250bc49bbd2266c76e7b62",
        "courseCode": "CS301",
        "courseName": "Operating Systems",
        "courseCredit": 3,
        "courseType": "Core",
        "contactHours": 3,
        "expectedNoOfClasses": 45,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 45,
        "noOfTutorialsTaken": 15,
        "semester": "672d2583b84a703a283a4ccd"
      }
    ]
  },
  {
    "_id": "6725b30b0f8e5f57c581bae7",
    "firstName": "Alice",
    "lastName": "Johnson",
    "email": "alicejohnson@example.com",
    "phoneNumber": "555-666-7777",
    "designation": "Lecturer",
    "courses": [
      {
        "_id": "67250bc49bbd2266c76e7b62",
        "courseCode": "CS301",
        "courseName": "Operating Systems",
        "courseCredit": 3,
        "courseType": "Core",
        "contactHours": 3,
        "expectedNoOfClasses": 45,
        "expectedNoOfTutorials": 15,
        "noOfClassesTaken": 45,
        "noOfTutorialsTaken": 15,
        "semester": "672d2583b84a703a283a4ccd"
      },
      {
        "_id": "6725b2370f8e5f57c581bae6",
        "courseCode": "CS201",
        "courseName": "Data Structures",
        "courseCredit": 4,
        "courseType": "Core",
        "contactHours": 4,
        "expectedNoOfClasses": 50,
        "expectedNoOfTutorials": 20,
        "noOfClassesTaken": 40,
        "noOfTutorialsTaken": 15
      }
    ]
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» courses|[object]|true|none||none|
|»» _id|string|true|none||none|
|»» courseCode|string|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCredit|integer|true|none||none|
|»» courseType|string|true|none||none|
|»» contactHours|integer|true|none||none|
|»» expectedNoOfClasses|integer|true|none||none|
|»» expectedNoOfTutorials|integer|true|none||none|
|»» noOfClassesTaken|integer|true|none||none|
|»» noOfTutorialsTaken|integer|true|none||none|
|»» semester|string|true|none||none|
|» _id|string|true|none||none|
|» firstName|string|true|none||none|
|» lastName|string|true|none||none|
|» email|string|true|none||none|
|» phoneNumber|string|true|none||none|
|» designation|string|true|none||none|

## GET getTeacherCourses

GET /api/performanceChairman/teachers/{id}

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|id|path|string| yes |none|

> Response Examples

```json
[
  {
    "_id": "67250bc49bbd2266c76e7b62",
    "courseCode": "CS301",
    "courseName": "Operating Systems",
    "courseCredit": 3,
    "courseType": "Core",
    "contactHours": 3,
    "expectedNoOfClasses": 45,
    "expectedNoOfTutorials": 15,
    "noOfClassesTaken": 45,
    "noOfTutorialsTaken": 15,
    "semester": "672d2583b84a703a283a4ccd"
  },
  {
    "_id": "6725b2370f8e5f57c581bae6",
    "courseCode": "CS201",
    "courseName": "Data Structures",
    "courseCredit": 4,
    "courseType": "Core",
    "contactHours": 4,
    "expectedNoOfClasses": 50,
    "expectedNoOfTutorials": 20,
    "noOfClassesTaken": 40,
    "noOfTutorialsTaken": 15
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» courseCode|string|true|none||none|
|» courseName|string|true|none||none|
|» courseCredit|integer|true|none||none|
|» courseType|string|true|none||none|
|» contactHours|integer|true|none||none|
|» expectedNoOfClasses|integer|true|none||none|
|» expectedNoOfTutorials|integer|true|none||none|
|» noOfClassesTaken|integer|true|none||none|
|» noOfTutorialsTaken|integer|true|none||none|
|» semester|string|false|none||none|

# TeacherDashboard

## GET showPriorityTasks

GET /api/teacher-dashboard/6722664b2722d82a38dd1fc8

> Response Examples

```json
[
  {
    "_id": "672267dd2722d82a38dd1fe9",
    "title": "Complete project proposal",
    "description": "Prepare the project proposal for CSE101.",
    "category": "Class",
    "priority": "orange",
    "deadline": "2024-02-15T12:00:00.000Z",
    "status": "todo",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "kanbanBoardId": "672267132722d82a38dd1fd6"
  },
  {
    "_id": "672267dd2722d82a38dd1fea",
    "title": "Review algorithms",
    "description": "Revise algorithms for CSE102.",
    "category": "Class",
    "priority": "red",
    "deadline": "2024-02-20T12:00:00.000Z",
    "status": "doing",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "kanbanBoardId": "672267132722d82a38dd1fd6"
  },
  {
    "_id": "672267dd2722d82a38dd1feb",
    "title": "Prepare for team meeting",
    "description": "Prepare agenda for the upcoming team meeting.",
    "category": "Others",
    "priority": "yellow",
    "deadline": "2024-02-25T12:00:00.000Z",
    "status": "todo",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "kanbanBoardId": "6734d882e76ca1409266c6ac"
  },
  {
    "_id": "6734d92fe76ca1409266c6b3",
    "title": "Class 15",
    "description": "Linked list class",
    "category": "Others",
    "priority": "blue",
    "deadline": "2024-02-25T12:00:00.000Z",
    "status": "todo",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "kanbanBoardId": "6734d882e76ca1409266c6ac"
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» _id|string|true|none||none|
|» title|string|true|none||none|
|» description|string|true|none||none|
|» category|string|true|none||none|
|» priority|string|true|none||none|
|» deadline|string|true|none||none|
|» status|string|true|none||none|
|» createdAt|string|true|none||none|
|» kanbanBoardId|string|true|none||none|

# ReportGeneration

## GET getCourseReport

GET /api/report-generation/6722664b2722d82a38dd1fc8

> Response Examples

```json
{
  "report": "## Course: Introduction to Computer Science (CSE101)\n\n**Report:**\n\nBased on the performance analysis, here's a summary of the course:\n\n**Summary:**\n\n* The student took 10 out of 16 planned classes, which means they missed 6 classes.\n* The student attended 5 out of 8 planned tutorials, which means they missed 3 tutorials.\n\n**Performance Metrics:**\n\n* Class Attendance Rate: 62.5% (10/16)\n* Tutorial Attendance Rate: 62.5% (5/8)\n\n**Recommendations:**\n\n1. **Attend all classes**: Missing classes can lead to missing important lectures, discussions, and assignments. Attend as many classes as possible to stay on top of the course material.\n2. **Catch up on missed classes**: If you've missed classes, try to catch up by:\n\t* Reviewing class notes and materials\n\t* Asking classmates or the instructor for help\n\t* Watching video recordings or online lectures (if available)\n3. **Take advantage of tutorials**: Tutorials provide valuable hands-on experience with coding concepts. Attend as many tutorials as possible to reinforce your understanding.\n4. **Prioritize assignments and projects**: Missing classes can impact assignment and project deadlines. Prioritize completing assignments on time, even if you've missed a class or two.\n5. **Communicate with the instructor**: If you're struggling to keep up, inform the instructor about your situation. They may be able to provide additional support or accommodations.\n\n**Action Plan:**\n\n1. Review notes and materials for all classes attended so far.\n2. Catch up on any missed lectures by watching video recordings or asking classmates for help.\n3. Attend all remaining scheduled classes and tutorials.\n4. Prioritize completing assignments and projects, even if you've missed a class or two.\n5. Regularly check the instructor's website and email for updates and announcements.\n\nBy following these recommendations, the student can improve their performance in CSE101 and stay on track to succeed in the course.\n\n## Course: Data Structures (CSE102)\n\n**Report:**\n\nBased on the provided information, here's an analysis of the performance for the course \"Data Structures\" (CSE102):\n\n1. **Class Performance**:\n   - Planned Classes: 16\n   - Classes Taken: 12\n   - This suggests that you attended approximately 75% of the planned classes, which is a good attendance rate.\n\n2. **Tutorial Performance**:\n   - Planned Tutorials: 8\n   - Tutorials Taken: 6\n   - This indicates that you attended only 75% of the planned tutorials, which may have affected your understanding and preparation for class discussions.\n\nRecommendations:\n\n1. **Improve Attendance**: Try to attend all classes and tutorials to ensure that you don't miss any crucial lectures or discussions.\n2. **Make Up for Missed Tutorials**:\n   - Review the notes and materials from the missed tutorials to stay up-to-date with the course material.\n   - Consider speaking with your instructor or a classmate who attended the tutorial to fill in the knowledge gap.\n\n3. **Stay Engaged**: Actively participate in class discussions, ask questions, and engage with the material to deepen your understanding of data structures.\n4. **Seek Additional Resources**:\n   - Use online resources, textbooks, or study groups to supplement your learning if you find that certain topics are challenging.\n   - Explore real-world applications of data structures to make the subject more relevant and interesting.\n\nBy following these recommendations, you can improve your performance in \"Data Structures\" (CSE102) and better grasp the concepts.\n\n"
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» report|string|true|none||none|

# SemesterProgress(Exam Committee)

## GET getSemesterProgress

GET /api/progress/672dd80793fa89dc85341288

> Response Examples

```json
{
  "overallProgress": "68.42",
  "coursesProgress": [
    {
      "courseId": "672254752aa1c8c9c3b536e4",
      "courseName": "Data Structures",
      "courseCode": "CSE203",
      "lectureProgress": "86.67",
      "tutorialProgress": "66.67"
    },
    {
      "courseId": "67225f332aa1c8c9c3b536f2",
      "courseName": "Mathematics",
      "courseCode": "CSE101",
      "lectureProgress": "66.67",
      "tutorialProgress": "20.00"
    }
  ]
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» overallProgress|string|true|none||none|
|» coursesProgress|[object]|true|none||none|
|»» courseId|string|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCode|string|true|none||none|
|»» lectureProgress|string|true|none||none|
|»» tutorialProgress|string|true|none||none|

# MessagingSystem

## POST sendMessage

POST /api/messaging-system/send

> Body Parameters

```json
{
  "senderId": "63f8e2d3b14c5a5f7e8b45d9",
  "recipientId": "63f8e2d3b14c5a5f7e8b45da",
  "content": "Hello, the meeting has been rescheduled to 3 PM.",
  "timestamp": "2024-11-04T10:00:00.000Z",
  "status": "sent"
}
```

### Params

|Name|Location|Type|Required|Description|
|---|---|---|---|---|
|body|body|object| no |none|
|» senderId|body|string| yes |none|
|» recipientId|body|string| yes |none|
|» content|body|string| yes |none|
|» timestamp|body|string| yes |none|
|» status|body|string| yes |none|

> Response Examples

```json
{
  "success": true,
  "message": "Message sent successfully",
  "confirmation": "Message sent at 2024-11-15T10:10:15.546Z",
  "data": {
    "sender": "63f8e2d3b14c5a5f7e8b45d9",
    "recipient": "63f8e2d3b14c5a5f7e8b45da",
    "content": "Hello, the meeting has been rescheduled to 3 PM.",
    "status": "sent",
    "_id": "67371e07995f81648fe75c81",
    "timestamp": "2024-11-15T10:10:15.469Z",
    "__v": 0
  }
}
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» success|boolean|true|none||none|
|» message|string|true|none||none|
|» confirmation|string|true|none||none|
|» data|object|true|none||none|
|»» sender|string|true|none||none|
|»» recipient|string|true|none||none|
|»» content|string|true|none||none|
|»» status|string|true|none||none|
|»» _id|string|true|none||none|
|»» timestamp|string|true|none||none|
|»» __v|integer|true|none||none|

# ClassTutOverview

## GET getClassTutOverview

GET /api/class-overview/67231e78e9149d65a5d2d8d0

> Response Examples

```json
[
  {
    "courseDetails": {
      "courseName": "Introduction to AI",
      "courseCode": "AI101",
      "courseCredit": 3,
      "courseType": "Core",
      "contactHours": 45
    },
    "expectedNoOfClasses": 20,
    "noOfClassesTaken": 15,
    "expectedNoOfTutorials": 10,
    "noOfTutorialsTaken": 6,
    "progressStatus": "Good"
  },
  {
    "courseDetails": {
      "courseName": "Data Science Basics",
      "courseCode": "DSB201",
      "courseCredit": 4,
      "courseType": "Elective",
      "contactHours": 60
    },
    "expectedNoOfClasses": 25,
    "noOfClassesTaken": 20,
    "expectedNoOfTutorials": 8,
    "noOfTutorialsTaken": 6,
    "progressStatus": "Very good"
  }
]
```

### Responses

|HTTP Status Code |Meaning|Description|Data schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### Responses Data Schema

HTTP Status Code **200**

|Name|Type|Required|Restrictions|Title|description|
|---|---|---|---|---|---|
|» courseDetails|object|true|none||none|
|»» courseName|string|true|none||none|
|»» courseCode|string|true|none||none|
|»» courseCredit|integer|true|none||none|
|»» courseType|string|true|none||none|
|»» contactHours|integer|true|none||none|
|» expectedNoOfClasses|integer|true|none||none|
|» noOfClassesTaken|integer|true|none||none|
|» expectedNoOfTutorials|integer|true|none||none|
|» noOfTutorialsTaken|integer|true|none||none|
|» progressStatus|string|true|none||none|


