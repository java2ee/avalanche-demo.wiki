<html>
<body>
<h1>Реализация функции</h1>

<p>
В качестве функции может быть использован любой класс, имеющий конструктор по умолчанию (без параметров).
</p>

<p>
Пример реализации функции:
</p>
<pre>
package ru.funsys.demo.avalanche;

import java.util.Hashtable;

/**
&nbsp;\* Демонстрационный класс реализации функции
&nbsp;\* 
&nbsp;\* @author Валерий Лиховских
&nbsp;*/
public class DemoFunction {

	String process = ManagementFactory.getRuntimeMXBean().getName();

	/**
	 * Конструктор класса 
	 */
	public DemoFunction() {
	}

	/**
	 * Получить информацию об операционной системе.
	 * 
	 * Из системных свойств выбираются значения
	 * <b>os.name</b> - имя ОС,
	 * <b>os.version</b> - версия ОС
	 * и <b>PID@name</b> - идентификатор процесса и имя сервера 
	 * 
	 * @return именованный список с параметрами ОС
	 */
	public Hashtable&lt;String, String&gt; getInfo() {
		Hashtable&lt;String, String&gt; result = new Hashtable&lt;String, String&gt;();
		result.put("os.name", System.getProperty("os.name"));
		result.put("os.version", System.getProperty("os.version"));
		result.put("PID@name", process);
		return result;
	}
	
}
</pre>

<p>
Для подключения класса функции необходимо добавить в конфигурационный файл секцию:
</p>
<pre class="displayxml">
	&lt;function <keyword>class=</keyword><string>"ru.funsys.demo.avalanche.DemoFunction"</string> <keyword>name=</keyword><string>"info-function"</string> /&gt;
</pre>
<p>
Где, атрибут <b>name</b> определяет имя функции, под которым экземпляр класса DemoFunction
будет известен функциональной системе.
</p>

</body>
</html>