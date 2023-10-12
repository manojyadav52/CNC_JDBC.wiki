Welcome to the CNC_JDBC wiki!


package t.a.r;

import java.sql.*;

public class MyDBclass {
	
	static final String JDBC_Driver="com.mysql.jdbc.Driver";
	static final String DB_URL="jdbc:mysql://localhost/manoj";
	
	static final String user="root";
	static final String pass="";

	public static void main(String[] args) throws ClassNotFoundException, SQLException {
		
		Connection conn=null;
		Statement stmt=null;
		
		Class.forName(JDBC_Driver);
		System.out.println("connect database");
		
		conn=DriverManager.getConnection(DB_URL,user,pass);
		System.out.println("connecting database");
		
		stmt=conn.createStatement();
		
		String sql="CREATE TABLE EMP_TABLES"+
					"(ID INTEGER NOT NULL,"+
					"FIRSTNAME VARCHAR(200),"+
					"AGE INTEGER,"+
					"EMAILID VARCHAR(200),"+
					"LASTNAME VARCHAR(200))";
					
		stmt.executeUpdate(sql);
		
		System.out.println("Database has been created successfull");
		

	}

}
