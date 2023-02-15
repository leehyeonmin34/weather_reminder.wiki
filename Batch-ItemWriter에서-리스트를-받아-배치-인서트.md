Spring Batch의 Step에선 reader, processor, writer가 각자의 역할을 수행하는데, 이 때 processor는 1개의 아이템을 받아 처리 후 그 1개의 아이템을 writer가 받아, 청크 사이즈만큼 모이면 write(List<T>) 메서드를 호출해 배치 인서트로 저장하는 구조입니다. 그런데 제가 만든 processor는 1개의 아이템을 받아 리스트를 writer에 보내주는 구조였습니다. 이렇게 되면 writer에선 일반 리스트가 아닌 중첩리스트를 받는 write(List<List<T>>)가 이뤄지기 때문에, 기존 JdbcBatchItemWriter로는 저장할 수 없었습니다.

그래서 ItemWriter<T>가 아닌 ItemWriter<List<T>>를 구현하는 클래스를 만들고, write 메서드를 오버라이드해서, 인자로 받은 중첩리스트를 flattening하고, 생성자로 주입된 ItemWriter<T>의 write 메서드를 호출함으로써 BatchInsert를 수행했습니다.

![IMG_2A5BE69742A6-1](https://user-images.githubusercontent.com/66104031/219055549-722c3349-d700-4b45-9004-dd60f38cdd4c.jpeg)


[🔗 중첩 리스트를 받아 배치 인서트를 수행하는 커스텀 Writer 클래스](https://github.com/leehyeonmin34/weather_reminder/blob/main/src/main/java/com/leehyeonmin34/weather_reminder/global/batch/comon/JdbcBatchListItemWriter.java)
```java
@RequiredArgsConstructor
@Slf4j
public class JdbcBatchListItemWriter<T> implements ItemWriter<List<T>>, ItemStream, InitializingBean {

    private final JdbcBatchItemWriter<T> delegate;

    @Override
    public void write(List<? extends List<T>> items) throws Exception {
        final List<T> flattenedList = new ArrayList<>();
        for (final List<T> list : items) {
            flattenedList.addAll(list);
        }

        log.info("Executing batch with " + flattenedList.size() + " items in listItemWriter");
        log.info(flattenedList.toString());
        delegate.write(flattenedList);
    }
```

[🔗 일반 ItemWriter를 주입받아, 리스트를 저장하는 ItemWriter를 생성](https://github.com/leehyeonmin34/weather_reminder/blob/main/src/main/java/com/leehyeonmin34/weather_reminder/global/batch/load_info/MultiThreadLoadInfoBatch.java)
```java
@Bean(JOB_NAME + "_loadInfoWriter")
    @StepScope
    public JdbcBatchListItemWriter<WeatherInfo> loadInfoWriter() {
        log.info("********** loadInfoWriter Created");
        String sql = "insert into weather_info(base_time, fcst_time, region, data_type, val) values(:baseTime, :fcstTime, :weatherRegion, :weatherDataType, :value)";
        JdbcBatchItemWriter<WeatherInfo> itemWriter = new JdbcBatchItemWriterBuilder<WeatherInfo>()
                .dataSource(dataSource)
                .itemSqlParameterSourceProvider(loadInfoItemSqlParameterSourceProvider)
                .sql(sql)
                .build();
        itemWriter.afterPropertiesSet();

        return new JdbcBatchListItemWriter<>(itemWriter);
    }
```