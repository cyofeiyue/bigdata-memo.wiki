
`import java.sql.Connection;`
`import java.sql.DriverManager;`
`import java.sql.PreparedStatement;`
`import java.sql.ResultSet;`
`import java.sql.SQLException;`
`import java.sql.Statement;`
`import java.text.SimpleDateFormat;`
`import java.util.Date;`
`import java.util.ResourceBundle;`
`import java.util.Scanner;`




`public class MysqlNetSpeed {`
	
	`static String drivername = "com.mysql.jdbc.Driver";`
	
	`/**`
	 `* 运行： `
	 `* java -XX:MaxPermSize=128M -Xmx15G -Xms10G -cp .:/app/mycat1.6.5/lib/mysql-connector-java-5.1.35.jar com.hw.MysqlNetSpeed`
	 `* 使用，sql支持换行，使用双//表示sql结束，真正触发执行：`
	 `* select ID0,ID1 from bms_gdm_ObjectTab`
	 `* //`
	 `* 结果：每一百万行打印一次，最终打印获取的总条数跟耗时（毫秒）`
	 `* @param args`
	 `* @throws SQLException`
	 `*/`
	`public static void main(String[] args) throws SQLException  {`
		`//1. 读取ip、端口、用户名、密码、数据库名称 创建连接`
		`String jdbcTemplate = "jdbc:mysql://{ip}:{port}/{db}";`
		`ResourceBundle resource = ResourceBundle.getBundle("com/hw/MysqlNetSpeed");//test为属性文件名，放在包com.mmq下，如果是放在src下，直接用test即可  `
		`String ip = resource.getString("jdbc.ip");  `
		`String port = resource.getString("jdbc.port");  `
		`String db = resource.getString("jdbc.db");  `
		`String username = resource.getString("jdbc.username");  `
		`String password = resource.getString("jdbc.password"); `
		`String url = jdbcTemplate.replace("{ip}", ip).replace("{port}", port).replace("{db}", db);`
		`Connection conn = null;`
		`try {`
			`Class.forName(drivername);`
			`conn = DriverManager.getConnection(url, username, password);`
			`print("get conn success");`
		`} catch (ClassNotFoundException | SQLException e) {`
			`print(e.getMessage() + ", programe exit");`
			`e.printStackTrace();`
			`return;`
		`}`
		
		`//2. 从屏幕读取sql 去执行，只执行select，循环获取从条数后结束，得到执行耗时`
		`Scanner sc = new Scanner(System.in);`
		`StringBuffer sb = new StringBuffer();`
		`while(sc.hasNextLine()){`
			`String line = sc.nextLine();`
			`//以//为执行符号`
			`if(line.equalsIgnoreCase("//")){`
				`PreparedStatement ps = null;`
				`Statement s = null;`
				`ResultSet rs = null;`
				`try {`
					`print("begin to query");`
					`long startTime = System.currentTimeMillis();`
`//					ps = conn.prepareStatement(sb.toString());`
`//					rs = ps.executeQuery();`
					`s = conn.createStatement();`
					`print("get statement");`
					`rs = s.executeQuery(sb.toString());`
					`print("get rs");`
					`int count = 0;`
		            `while (rs.next())`
		            `{`
		                `++count;`
		                `if(count % 100000 == 0){`
		                	`print("rs row number:"+ count);`
		                `}`
		            `}`
		            `long resultTime = System.currentTimeMillis();`
		            `print("query cost:"+(resultTime - startTime)+",get rows:"+count);`
				`} catch (SQLException e) {`
					`print("excute sql:"+sb.toString()+","+e.getMessage());`
					`e.printStackTrace();`
				`} finally {`
					`sb.delete(0, sb.length());`
					`close(ps);`
		        	`close(rs);`
				`}`
			`}else if(line.equalsIgnoreCase("bye")){`
				`break;`
			`}else {`
				`sb.append(line);`
			`}`
		`}`
		
		`conn.close();`
		
	`}`

	`private static void close(AutoCloseable obj) {`
		`if (null != obj) {`
			`try {`
				`obj.close();`
			`} catch (Exception e) {`
				`e.printStackTrace();`
			`}`
		`}`
	`}`
	  
	`public static void print(String s){`
    	`StringBuffer sb = new StringBuffer();`
    	`sb.append(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(new Date())).append(" ").`
    		`append(Thread.currentThread().getName()).append("  ").append(s);`
    	`System.out.println(sb);`
    `}`
`}`
