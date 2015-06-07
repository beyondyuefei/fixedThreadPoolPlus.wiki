how to use ?  

demo:

// test
    public static void main(String[] args) throws Exception {
        //共10个线程资源，且没有缓冲队列，方便直接报错
        Executor ex = FixedThreadPoolPlus.newFixedThreadPools(10, 0, "test-thredpool-plus",
                "FixedThreadPoolPlus");
        // 4
        for (int i = 0; i < 4; i++) {
            ex.execute(new Runnable() {
                @Override
                public void run() {
                    while (true) {
                        try {
                            Thread.sleep(5000);
                        } catch (InterruptedException e) {
                            e.printStackTrace();
                        }
                    }
                }
            });
        }

        // waiting for threadpool overflow ...
        for (int i = 4; i < 20; i++) {
            ex.execute(new Runnable() {
                @Override
                public void run() {
                    try {
                        while (true) {
                            URL url = new URL("http://121.121.121.121");
                            HttpURLConnection httpUrlConnection = (HttpURLConnection) url
                                    .openConnection();
                            httpUrlConnection.setRequestMethod("GET");
                            httpUrlConnection.setDoInput(true);
                            httpUrlConnection.setConnectTimeout(3000);
                            httpUrlConnection.setReadTimeout(3000);

                            if (httpUrlConnection.getResponseCode() != HttpURLConnection.HTTP_OK) {

                            }
                        }
                    } catch (Exception e) {
                        //ignore
                    }
                }
            });
        }
    }