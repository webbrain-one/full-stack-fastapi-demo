

# Full Stack FastAPI Demo

Built entirely according to the official example to create a FastAPI frontend-backend separated demo, without using Docker. The database uses SQLite3.

This project documents the entire architecture and common configuration settings to facilitate rapid template generation in the future.



## Backend

### Dependencies

* FastAPI

* Version management: `poetry`

* Database: `SQLite3` and `SQLAlchemy`

   

### Architecture

Architecture: MVC

`app/api` is V

`db`, `models`, `schemas`, `crud` are M

`main`, `core`, etc. are C

## Frontend

### Dependencies

* `Vue`

* `Vuetify`

   

## References

* Official template generator [full-stack-fastapi-postgresql](https://github.com/tiangolo/full-stack-fastapi-postgresql)
* [Simple tutorial on Bilibili, skipping Docker](https://www.bilibili.com/video/BV1M5411t7bn)
* [fastapi-mysql-generator](https://github.com/CoderCharm/fastapi-mysql-generator)
