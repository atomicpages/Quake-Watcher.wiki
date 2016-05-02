### Caching Response
~~~java
import edu.sdsu.watcher.quake.EarthquakeService;

import java.util.List;

public class Sample {

	public static void main(String[] args) {
		// .json is saved in directory on desktop
		EarthquakeService usgs = new EarthquakeService(true, "/Users/janedoe/Desktop/cache");
		List<Earthquake> quakes = usgs.getEarthquakes("significant", "month");

		for(Earthquake quake : quakes) {
			System.out.println(quake.getDescription());
		}
	}

}
~~~

### Reading from Cache
~~~java
import edu.sdsu.watcher.quake.EarthquakeService;

import java.util.List;
import java.io.File;

public class Sample {

	public static void main(String[] args) {
		// .json is saved in directory on desktop
		EarthquakeService usgs = new EarthquakeService(new File("/Users/janedoe/Desktop/cache/cache.json"));
		List<Earthquake> quakes = usgs.getEarthquakes("significant", "month");

		for(Earthquake quake : quakes) {
			System.out.println(quake.getDescription());
		}
	}

}
~~~