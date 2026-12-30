Migration with Live Data – Split Full Name into Two Fields

In this task, I implemented a Django data migration to split an existing "full_name" field into two separate fields: "first_name" and "last_name".

Used Django ORM migrations to safely transfer existing student records into the new fields without losing data. Handled both full names and single-word names during the migration process.

Tested the migration on a copy of the existing database to ensure data integrity and verified that all student details were correctly transferred. Also tested the rollback process to understand how to return to the previous migration if needed.

Key Features:

- Split full_name into first_name and last_name
- Django data migration implementation
- Existing data preservation
- Single-word name handling
- Database copy testing
- Migration rollback support
- Student data verification
- Django Admin integration

Technologies Used:

Python | Django | Django ORM | SQLite | VS Code

What I Learned:

Learned how to perform database schema changes using Django data migrations, preserve existing records, handle different name formats, test migrations safely, and roll back changes when required.

#Python #Django #DataMigration #DatabaseMigration #DjangoORM #LiveDataMigration #DatabaseManagement #DataIntegrity #SchemaMigration #BackendDevelopment #SQLite #WebDevelopment #FullStackDevelopment #InternshipProject #CodingJourney #LearningAndDevelopment# Migration-with-Live-Data-Split-Full-Name-into-Two-Fields