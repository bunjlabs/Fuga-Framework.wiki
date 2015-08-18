There is an example of init.d startup script for your Fuga application:

```
#!/bin/sh
### BEGIN INIT INFO
# Provides:          fuga-example
# Required-Start:    $local_fs $remote_fs $network $syslog
# Required-Stop:     $local_fs $remote_fs $network $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Start/stop fuga-example web server
# Description:       starts fuga-example using start-stop-daemon
### END INIT INFO

SERVICE_NAME=fuga-example
USEDIR=/usr/fuga-example
CLASSPATH=lib/*
MAINCLASS=com.example.FugaExampleApp

PID_PATH_NAME=$USEDIR/$SERVICE_NAME.pid
JAVA_BIN=/usr/bin/java
start () {
    start-stop-daemon -Sbmx $JAVA_BIN -p $PID_PATH_NAME -d $USEDIR -- -cp "$CLASSPATH" "$MAINCLASS"
}

stop () {
	start-stop-daemon -Kp $PID_PATH_NAME
	if [ -f $PID_PATH_NAME ]; then
	    rm $PID_PATH_NAME
	fi
}

case $1 in
    start)
        echo "Starting $SERVICE_NAME ..."
        if [ ! -f $PID_PATH_NAME ]; then
            start
            echo "$SERVICE_NAME started"
        else
            echo "$SERVICE_NAME is already running"
        fi
    ;;
    stop)
        if [ -f $PID_PATH_NAME ]; then
            echo "Stopping $SERVICE_NAME ..."
            stop
            echo "$SERVICE_NAME stopped"
        else
            echo "$SERVICE_NAME is not running"
        fi
    ;;
    restart)
	    echo "Restarting $SERVICE_NAME ..."
        if [ -f $PID_PATH_NAME ]; then
            stop
			echo "$SERVICE_NAME stopped"
			start
            echo "$SERVICE_NAME started"
        else
            echo "$SERVICE_NAME is not running"
        fi
    ;;
	*)
		echo "Usage: $SERVICE_NAME {start|stop|restart|}" >&2
		exit 1
	;;
esac
```