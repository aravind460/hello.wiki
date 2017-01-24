import java.io.BufferedReader;
import java.io.InputStreamReader;

public class Hello2 {

	public static void main(String[] args) {

		new Thread(new Runnable() {

			String fileName;

			public void run() {

				fileName = getStatus();

				/*
				 * for (int i = 1; i < 3; i++) {
				 * System.out.println("111111111111111111111"); }
				 */

				new Thread(new Runnable() {

					public void run() { /* do thread2 work */

						System.out.println(fileName);
						/*
						 * for (int i = 1; i < 10000; i++) { System.out
						 * .println("222222222222222222222222222"); }
						 */
					}
				}).start();

			}
		}).start();
	}

	private static String getStatus() {

		ExecuteShellComand obj = new ExecuteShellComand();
		String domainName = "google.com";
		// in windows
		String command = "ping -n 3 " + domainName;
		Process p;
		
		try {

			// code here write here all the shell script code .
			// shell script will write log file to one location.
			// that location and file we have to give as input to next threrad.
			//

			/*
			 * p = Runtime.getRuntime().exec(command);
			 * 
			 * p.waitFor(); BufferedReader reader = new BufferedReader(new
			 * InputStreamReader( p.getInputStream()));
			 * 
			 * String line = ""; while ((line = reader.readLine()) != null) {
			 * System.out.print(line + "\n"); }
			 */
		} catch (Exception e) {
			e.printStackTrace();
		}
		// send the log file name here as string instead of boolean true /
		// false.
		// return filename;
		return "";
	}

}
