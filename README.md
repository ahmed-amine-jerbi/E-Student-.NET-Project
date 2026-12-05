# E-Student desktop

A Windows Forms version of [E-Student](https://github.com/ahmed-amine-jerbi/E-Student-Platform), the
classroom platform I built in PHP for my end-of-year project at ESEN. It runs on the same MySQL
database, so an account made on the website signs in here too, and the other way round.

What it does:

- Sign up and log in. Sign-up always creates a student account, and passwords are hashed with BCrypt,
  the same format the PHP site's `password_hash` produces.
- Admins see every user, can filter by name or role, and change a user's role.
- Teachers post homework (a title and a deadline) to the filière, level and group on their account.
- Students see the homework posted for their group, with the teacher's name and the deadline.

Every query uses parameters, including the admin's search by name and role.

![The admin loads every user, then filters by name and role](docs/images/e-student-dotnet-preview.webp)

https://github.com/user-attachments/assets/8ed4f2f4-e3bd-4de6-8169-bad8bb71be0b

<p>
  <img alt="The admin dashboard filtered to students whose name contains Ben, each row coloured by role." src="docs/images/admin-search.png" width="49%">
  <img alt="A student's homework list with the teacher, title and deadline, past deadlines in red and upcoming ones in green." src="docs/images/student-homework.png" width="49%">
</p>

## Run it

You need Windows, the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and a local
MySQL server (XAMPP or WAMP work).

1. Create a database named `pfa_esen_2026` and import the PHP project's dump,
   [`src/bases/pfa_esen_2026.sql`](https://github.com/ahmed-amine-jerbi/E-Student-Platform/blob/master/src/bases/pfa_esen_2026.sql),
   into it.
2. The app connects to `pfa_esen_2026` on `localhost` as `root` with no password, which is XAMPP's
   default. If your setup is different, change the connection string in `DatabaseHelper.cs`.
3. Build and start it:

   ```sh
   dotnet run --project ProjetNET.csproj
   ```

## Code

- `FormLogin.cs` and `FormCreateAccount.cs` handle sign-in and sign-up.
- `FormDashboardAdmin.cs`, `FormDashboardEnseignant.cs` and `FormDashboardEtudiant.cs` are the three
  role windows.
- `DatabaseHelper.cs` holds the MySQL connection, and `Session.cs` the signed-in user.
- `docs/rapport-sgbd-oracle.pdf` is the database part of the project, in French: class diagram,
  relational model, and the Oracle SQL and PL/SQL scripts.

Built with C#, .NET 10, Windows Forms, MySqlConnector and BCrypt.Net-Next.
