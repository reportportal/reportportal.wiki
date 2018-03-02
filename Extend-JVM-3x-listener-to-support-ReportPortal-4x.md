ReportPortal 4x introduced several new fields in reporting API. Unfortunately, JVM client use Jackson serialization library which fails on unknown fields by default. To fix that, we suggest extending ReportPortal listener with updated Jackson configuration. For example,

```java
public static class ReportPortal4Listener extends BaseTestNGListener {
		public ExtendedListener() {
			super(Injector.create(
					new ConfigurationModule(),
					override(new ReportPortalClientModule()).with((Module) binder -> binder.bind(Serializer.class).toProvider(() -> {
						ObjectMapper om = new ObjectMapper();
						om.setDateFormat(new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSSZ"));
						om.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
						return new JacksonSerializer(om);
					}), new TestNGAgentModule())
			);
		}
	}
```