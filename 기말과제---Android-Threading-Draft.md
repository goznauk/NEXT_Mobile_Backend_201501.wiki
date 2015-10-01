







https://docs.google.com/document/d/1z2ztscyJ5Z9hIEZW3dzXC4OxHT2XjzJJ09T0FpLoL0A/edit

제출 방식 : 
google docs에 리포트로 제출하시고, 소스코드는  google docs  리포트에  자세한 설명과 어떻게 문제를 만들고, 검증했는지 이해할수 있도록 상세하게 기술 부탁드립니다. 

총 점수 40점)


1.이 문서를 A4 1페이지로 요약 정리하세요 (5)
http://developer.android.com/training/efficient-downloads/efficient-network-access.html 

2.Thread (10)
1) Painless Threading을 읽고 핵심 내용을 요약하시오 
http://android-developers.blogspot.kr/2009/05/painless-threading.html

2) Thread 커뮤니케이션 수단으로 제공되는 아래 방법의 각각의 장,단점을 쓰시오
AsyncTask
Handler - MessageQueue - Looper

3. AsyncTaks 와 Handler(10)
3-1) AsyncTask 가 안드로이드 운영체제 별로 상이하게 수행됩니다. 어떻게 상이하게 동작할까요?
힌트1) 구글 개발자 문서에서 AsyncTask와 안드로이드 asynctask 소스를 참고하여 설명하시오 
2.3 GB - 
https://android.googlesource.com/platform/frameworks/base.git/+/gingerbread/core/java/android/os/AsyncTask.java
4.4 KK - 
https://github.com/android/platform_frameworks_base/blob/master/core/java/android/os/AsyncTask.java


3-2) 실제 차이가 어떻게 발생하는지 간단한 예제 코드를 만들어 증명하시오 
예 ) 이미지를 여러개 다운로드 받아 화면에 그려주는 앱을 만드면 됨. 

3-3) AsyncTask가 가져오는 버전별 문제를 해결하기 위한 handler를 사용하여 코드를 개선하시오. 

4. NEXTGRAM 최종 버전의 품질을 개선해라.  (10)
1) lint를 사용하여 발생하는 문제를 잡으세요.
2) strict mode를 사용하여 문제를 잡으세요  


5. 안드로이드에서 제안하는 IPC 방식을 나열하고, 각자의 장단점을 나열하세요  (5)


6. 보너스 문제 
안드로이드 성능 개선 자료를 참고하요 NEXTGram의 코드에 개선을 해보세요. (5) 
- 밧데리 상태에 따른 대응 방법
- 네트워크 상태를 고려한 폴링 방법  등 



---



#1. Optimizing Downloads for Efficient Network Access 요약 정리

인터넷 접속을 위해 무선 통신을 하는 것은 배터리 손실의 주요 원인이다. 배터리 손실을 줄이기 위한 방법들을 소개한다.

## Radio State Machine

항상 무선 성능을 최대로 유지하는 것은 배터리 소모가 심하므로, 세 가지 에너지 상태에 따라 무선 성능을 조절한다.

- Full Power : 무선 성능을 최대로 한다.
- Low Power : 성능을 낮춰 Full Power에 비해 50%의 배터리 소모를 한다.
- Standby : 연결된 네트워크가 없거나 불필요할때 성능을 최대한 떨어뜨린다.

Low Power -> Full Power에는 1.5s, Full Power -> Standby는 2s 정도의 latency가 생기기 때문에 상태 변화를 줄이기 위해 Full->Low 5s, Low->Standby 12s의 buffer time을 두게 된다.

## How Apps Impact the Radio State Machine

네트워크 커넥션을 생성할 때마다 Full Power State가 되기 때문에 data transfer session이 생성될 경우 - 얼마나 짧은 작업이건 간에 - 최소 17초 이상의 buffer time동안 배터리 소모가 이루어진다. 따라서 data 통신은 자주 하는 것보다는 모아서 하는 것이 더 오래 Stanby 상태에 있게 되므로 배터리 소모가 적다.

## Prefetch Data

추후에 사용할 data를 prefetching하는 것은 사용자경험 측면에서도 도움되지만, 데이터 세션 수를 줄여 Radio State를 더 오래 Standby 상태에 머물게 함으로서 배터리를 절약할 수 있다. 하지만 사용한다는 것이 확실하지 않은 데이터를 너무 많이 받으면 오히려 낭비일 수 있다. Rough하게 50% 정도의 확률로 사용할 데이터는 6초(대략 1~2Mb)정도의 prefetch를 하면 된다.

## Batch Transfers and Connections

앞서 언급한 대로 약 20초 정도의 buffer time이 있기 때문에 매 20초마다 ping을 보내는 앱은 항상 배터리를 소모하게 된다. 데이터는 묶어서 최대한 한 번에 많이 보내는 것이 좋다. 따라서 당장 필요하지 않은 데이터는 Queue를 두고 당장 필요한 데이터를 다운받을 때 같은 세션에서 다운받는 것이 좋다.

## Reduce Connections

일반적으로 새 네트워크에 연결하는 것보다는 기존에 연결한 네트워크를 재사용하는 것이 좋다. 쿼리는 나누어 보내기보다는 한꺼번에 묶어서 보내고 받는 것이 좋다. 커넥션이 timeout으로 닫힐 때까지 기다리는 것은 낭비이지만, 너무 빨리 닫아 재사용할 수 없는 것 또한 낭비이다.

## Use the DDMS Network Traffic Tool to Identify Areas of Concern

Android DDMS는 네트워크 사용량 모니터를 포함한다. 네트워크 사용량 모니터를 통해 데이터를 언제 내려받는지 추적하고 최적화할 방법을 찾을 수 있다. 항상 데이터 통신이 일어나면 얼마나 적은 양의 데이터인지에 관계없이 20초정도는 배터리를 소모한다는 것에 유의하라.

---

#2. Thread
#2.1. Painless Threading 요약
#2.2. Thread Communication : AsyncTask vs HandlerThread

#3. AsyncTask & Handler
#3.1. 운영체제별 AsyncTask의 차이

AsyncTask가 처음 도입되었을 때는 하나의 백그라운드 스레드에서 순차적으로 실행되었다. 하지만 API Level 4에서 여러 개의 스레드에서 병렬 처리하도록 변경되었고, API Level 13에서 다시 하나의 스레드에서 순차적으로 처리하게 바뀌었다.

API Level 11에 `AsyncTask.executeOnExecutor()`이 추가됨으로서 개발자가 순차/병렬 실행을 정할 수 있게 해 주었는데, API Level 13 이상의 버전에서 여러 개의 스레드를 이용해 병렬 처리를 하려면 `AsyncTask.executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR)`과 같은 식으로 사용하면 된다.



#3.2. 운영체제별 AsyncTask의 차이 : Example

```java

public class MainActivity extends Activity {
 
    TextView textView01, textView02;

    BackgroundTask1 task1, task2;
    int value1, value2
 
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
 
        textView01 = (TextView) findViewById(R.id.textView01);
        textView02 = (TextView) findViewById(R.id.textView02);

        Button executeBtn = (Button) findViewById(R.id.executeBtn);
        executeBtn.setOnClickListener(new OnClickListener() {
            public void onClick(View v) {
                task1 = new BackgroundTask1();
                task2 = new BackgroundTask2();
                task1.execute1(100);
                task2.execute2(100);
            }
        });
 
        // 취소 버튼 이벤트 처리
        Button cancelBtn = (Button) findViewById(R.id.cancelBtn);
        cancelBtn.setOnClickListener(new OnClickListener() {
            public void onClick(View v) {
                task1.cancel(true);
                task2.cancel(true)
            }
        });
    }

    class BackgroundTask1 extends AsyncTask<Integer , Integer , Integer> {
        protected void onPreExecute() {
            value = 0;
        }
 
        protected Integer doInBackground(Integer ... values) {
            while (isCancelled() == false) {
                value++;
                if (value >= 100) {
                    break;
                } else {
                    publishProgress(value);
                }
 
                try {
                    Thread.sleep(100);
                } catch (InterruptedException ex) {}
            }
 
            return value;
        }
 
        protected void onProgressUpdate(Integer ... values) {
            textView01.setText("task1 : " + values[0].toString());
        }
 
        protected void onPostExecute(Integer result) {
            textView01.setText("Finished.");
        }
 
        protected void onCancelled() {
            textView01.setText("Cancelled.");
        }
    }
}

    class BackgroundTask2 extends AsyncTask<Integer , Integer , Integer> {
        protected void onPreExecute() {
            value = 0;
        }
 
        protected Integer doInBackground(Integer ... values) {
            while (isCancelled() == false) {
                value++;
                if (value >= 100) {
                    break;
                } else {
                    publishProgress(value);
                }
 
                try {
                    Thread.sleep(50);
                } catch (InterruptedException ex) {}
            }
 
            return value;
        }
 
        protected void onProgressUpdate(Integer ... values) {
            textView02.setText("task2 : " + values[0].toString());
        }
 
        protected void onPostExecute(Integer result) {
            textView02.setText("Finished.");
        }
 
        protected void onCancelled() {
            textView02.setText("Cancelled.");
        }
    }
    
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.main, menu);
        return true;
    }
}
```

위 코드 실행시 TextView1이 0.1초에 한 번, TextView2가 0.05초에 한 번 바뀌면 이는 concurrent하게 실행되고 있는 것이고, 아니라면 sequential하게 실행되어 `sleep()`의 blocking 때문에 결과가 이상하게 나올 것이다.

#3.3. Version-independent AsyncTask

- Concurrent AsyncTask
```java
public class ConcurrentAsyncTask {
    public static void execute(AsyncTask as) {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.HONEYCOMB_MR2) { 
            as.execute(...);
        } else {
            as.executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR, ...);
        } 
    }
}

ConcurrentAsyncTask.execute(new SomeAsyncTask());
```

- Sequential AsyncTask

`Executors.newSingleThreadExecutor`이나 `HandlerThread` 사용해 구현 가능

```java


```

#4. NEXTGRAM 품질 개선

#5. Android IPC

같은 Process 내의 Thread간에는 보통 공유된 메모리 영역을 사용해 통신하지만, 서로 다른 Process의 Thread 사이에는 공유된 메모리 영역이 없기 때문에 Android InterProcess Communication은 Android Platform의 Binder Framework를 통해 이루어진다. 원래 Linux에서 제공하는 IPC로 signal, pipe, message queue, semaphores, shared memory 등 많은 방법이 있는데, Android의 Linux kernel에서는 이 부분이 Binder Framework로 대체되었다.
*SysV/POSIX SharedMemory를 제거하면서 ASHMEM(Anonymous Shared Memory)이라는 것을 추가했는데, 버전별 호환성 등 문제가 생길 여지가 많으므로 권장되지 않는다.*

Binder란 Kernel Space를 이용해 marshalling된 data와 method를 전달하는 RPC mechanism으로, client process가 server process의 method를 call하고 실행해 server process에 돌려주는 식으로 작동한다. Intent를 사용해 새로운 프로세스에서 Activity를 생성하는 경우를 살펴보면, User Space의 Intent가 Parcel에 담겨 Kernel Space의 Binder Driver에 전달되고, Binder Driver는 ActivityManagerService 인스턴스가 존재하는 system_server의 BinderThread에게 Intent가 담긴 Parcel을 전달한다. BinderThread는 자신이 보유한 Intent를 ActivityMangerService의 startActivity()의 인자로 넘기게 된다.

[Android 공식 개발자 문서](http://developer.android.com/training/articles/security-tips.html#IPC)에서는 Intent, Binder or Messenger with a Service, BroadcastReceiver 세 가지 방법을 사용하도록 권장하고 있다.

## Intent & Broadcast Receiver

인텐트와 브로드캐스트 리시버는 비동기 IPC로서, High-level의 IPC이다. 사용하기 쉬우나 복잡한 작업보다는 간단한 작업에 사용된다.

## Binder or Messenger with a Service

Messenger는 Handler를 이용한 방법으로, Messenger의 reference를 공유함으로서 Message Passing이 이루어진다. 이 때 모든 작업은 Single threaded하게 실행되기 때문에, MultiThreading이 필요한 경우 AIDL을 통해 직접 Binder를 조작해야 한다. 일반적으로 AIDL을 사용해 직접 조작하는 것은 권장되지 않는데, 엄청나게 복잡할 뿐더러 Thread Safety나 MultiThreading에 대해 고려해야 하기 때문이다.














---
---
---
---