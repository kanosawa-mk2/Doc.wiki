1. ServletContextListener を使う（Tomcat 10対応版）
Tomcat 10 では javax パッケージが jakarta に変更されているため、ServletContextListener を使用する場合は以下のように修正が必要です。

java
コピーする
編集する
import jakarta.servlet.ServletContextEvent;
import jakarta.servlet.ServletContextListener;
import java.util.logging.Logger;
import org.apache.catalina.connector.Connector;
import org.apache.catalina.core.StandardServer;
import org.apache.catalina.core.StandardService;
import org.apache.catalina.startup.Tomcat;

public class TomcatConfigLogger implements ServletContextListener {
    private static final Logger logger = Logger.getLogger(TomcatConfigLogger.class.getName());

    @Override
    public void contextInitialized(ServletContextEvent sce) {
        try {
            StandardServer server = (StandardServer) sce.getServletContext()
                .getAttribute("org.apache.catalina.Server");

            if (server != null) {
                StandardService service = (StandardService) server.findService("Catalina");
                for (Connector connector : service.findConnectors()) {
                    logger.info("Connector: " + connector.getProtocol());
                    logger.info("maxPostSize: " + connector.getMaxPostSize());
                    logger.info("maxPostCount: " + connector.getProperty("maxPostCount"));
                }
            }
        } catch (Exception e) {
            logger.warning("Failed to retrieve Tomcat settings: " + e.getMessage());
        }
    }

    @Override
    public void contextDestroyed(ServletContextEvent sce) {
        // Nothing to do
    }
}
Tomcat 10 では ServletContextListener のパッケージが jakarta.servlet に変更されていますので、注意してください。

2. JMX (MBean) を使う
JMX を使用して設定を取得する場合、Tomcat 10 でも同様の方法でログを出力できます。

java
コピーする
編集する
import javax.management.MBeanServer;
import javax.management.ObjectName;
import java.lang.management.ManagementFactory;
import java.util.logging.Logger;

public class TomcatJMXLogger {
    private static final Logger logger = Logger.getLogger(TomcatJMXLogger.class.getName());

    public static void logTomcatConnectorSettings() {
        try {
            MBeanServer mBeanServer = ManagementFactory.getPlatformMBeanServer();
            ObjectName name = new ObjectName("Catalina:type=Connector,port=8080");

            Integer maxPostSize = (Integer) mBeanServer.getAttribute(name, "maxPostSize");
            Integer maxPostCount = (Integer) mBeanServer.getAttribute(name, "maxPostCount");

            logger.info("Tomcat Connector Settings:");
            logger.info("maxPostSize: " + maxPostSize);
            logger.info("maxPostCount: " + maxPostCount);
        } catch (Exception e) {
            logger.warning("Failed to retrieve Tomcat settings via JMX: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        logTomcatConnectorSettings();
    }
}
この方法は Tomcat 10 でも動作します。

3. Tomcat の server.xml で設定を変更してログ出力
conf/server.xml の <Connector> 設定を変更して、ログ出力を詳細化することもできます。

xml
コピーする
編集する
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           enableLookups="true"
           maxPostSize="2097152"
           maxPostCount="100"
           debug="1" />
Tomcat 10 でもこの設定は有効です。

また、conf/logging.properties に以下を追加して、詳細なログを取得できます。

ini
コピーする
編集する
org.apache.catalina.core.StandardService.level = FINE
org.apache.catalina.connector.level = FINE
4. Tomcat の AccessLogValve を使う
Tomcat のバルブ（Valve）を使用すると、リクエストごとに maxPostSize や maxPostCount の情報をログに出力できます。

conf/server.xml に以下の Valve を追加：

xml
コピーする
編集する
<Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
       prefix="post-size-log" suffix=".txt"
       pattern="%t maxPostSize=%{maxPostSize}r maxPostCount=%{maxPostCount}r"/>