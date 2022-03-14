# Users
|   column name   |  datatype |        details        |
|:---------------:|:---------:|:---------------------:|
|        id       |    int    | not null, primary key |
|    username     |  varchar  |    not null, unique   |
|      email      |  varchar  |    not null, unique   |
| hashed_password |  varchar  |        not null       |
|    createdAt    | timestamp |        not null       |
|    updatedAt    | timestamp |        not null       |

# Posts
|   column name   |  datatype |        details        |
|:---------------:|:---------:|:---------------------:|
|        id       |    int    | not null, primary key |
|     user_id     |    int    |      not null         |
|      title      |  varchar  |    not null, unique   |
|   description   |    text   |        not null       |
|    createdAt    | timestamp |        not null       |
|    updatedAt    | timestamp |        not null       |

# Comments
|   column name   |  datatype |        details        |
|:---------------:|:---------:|:---------------------:|
|        id       |    int    | not null, primary key |
|     user_id     |    int    |      not null         |
|     post_id     |    int    |      not null         |
|     parent_id   |    int    |                       |
|     content     |   text    |      not null         |
|    createdAt    | timestamp |        not null       |
|    updatedAt    | timestamp |        not null       |

# Votes
|   column name   |  datatype |        details        |
|:---------------:|:---------:|:---------------------:|
|        id       |    int    | not null, primary key |
|     user_id     |    int    |      not null         |
|     post_id     |    int    |      not null         |
|       vote      |   bool    |      not null         |
|     content     |   text    |      not null         |
|    createdAt    | timestamp |      not null         |
|    updatedAt    | timestamp |      not null         |

![Capture](https://user-images.githubusercontent.com/92738445/158272780-0bd105a8-c6d4-4324-8f8f-7887ee6bd344.PNG)
