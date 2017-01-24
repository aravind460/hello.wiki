
public class Hello {
	public static void main(String[] a) {
    Thread first = new Thread(new Runnable() {
        
        public void run() {
        	 
        	for(int i=0;i<20000;i++){
        		System.out.println("111111111111111111");
        	}
        }
    });

    Thread second = new MyThread(first);
    first.start();
    second.start();

 
}

	public static class MyThread extends Thread {

		private Thread predecessor;

		public MyThread(Thread predecessor) {
			this.predecessor = predecessor;
		}

		public void run() {
			if (predecessor != null && predecessor.isAlive()) {
				try {
					predecessor.join();
				} catch (InterruptedException e) {
				}
			}
 
		}
	}

}