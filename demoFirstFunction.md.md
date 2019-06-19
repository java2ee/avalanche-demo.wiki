# Реализация функции

В качестве функции может быть использован любой класс, имеющий конструктор по умолчанию (без параметров).

Пример реализации функции:
```java
package ru.funsys.demo.avalanche;

import java.util.Hashtable;

/**
 * Демонстрационный класс реализации функции
 * 
 * @author Валерий Лиховских
 */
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
	public Hashtable<String, String> getInfo() {
		Hashtable<String, String> result = new Hashtable<String, String>();
		result.put("os.name", System.getProperty("os.name"));
		result.put("os.version", System.getProperty("os.version"));
		result.put("PID@name", process);
		return result;
	}
	
}
```

Для подключения класса функции необходимо добавить в конфигурационный файл секцию:

```xml
<function class="ru.funsys.demo.avalanche.DemoFunction" name="info-function" />
```

Где, атрибут <b>name</b> определяет имя функции, под которым экземпляр класса DemoFunction
будет известен функциональной системе.

