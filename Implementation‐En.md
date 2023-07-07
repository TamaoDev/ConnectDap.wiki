## These are some examples of ConnectDap implementation



    public class ContextSqlserver : DbSource
    {
        static string Source = "(LocalDB)\\MSSQLLocalDB";
        static string database = "localTestDb";
        private static readonly IDbConnection Connection = new SqlConnection(String.Format("data source={0};Initial Catalog={1};Integrated 
                                                                                            Security=True",Source,database));
        public ContextSqlserver() : base(Connection) { }
    }

    public class ContextMySql: DbSource
    {
        static string server = "127.0.0.1";
        static string user = "tamaoroot";
        static string pwd = "12345678?9";
        static string database = "localTestDb";

        private static readonly IDbConnection Connection = new MySqlConnection(string.Format("server={0};user={1};pwd={2};database= 
                                                                                        {3};SslMode=none", server, user, pwd, database));
        public ContextMySql() : base(Connection) { }
    }


In the case of the ContextSql class, it uses an SqlConnection connection to connect to a local SQL Server database. The connection string is constructed using the values of Source and database, which represent the SQL Server instance and the database name, respectively.

In the case of the ContextMySql class, it uses a MySqlConnection connection to connect to a MySQL database. The connection string is constructed using the values of server, user, pwd, and database, which represent the MySQL server, user, password, and database name, respectively.

Both classes inherit from DbSource, indicating that they have additional functionalities specific to that base class.

To use these classes, you will need to have the necessary libraries for working with SQL Server and MySQL in your project. For example, for SQL Server, you should have the System.Data.SqlClient NuGet package installed, and for MySQL, you should have the MySql.Data NuGet package installed.

Make sure to include the corresponding namespaces in your source code file to use the SqlConnection, MySqlConnection, and IDbConnection classes.

Remember that these examples only represent the basic configuration of database connections and may require additional adjustments according to your specific needs, such as authentication, security settings, etc.