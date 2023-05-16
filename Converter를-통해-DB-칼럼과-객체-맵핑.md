# 문제
프로젝트를 진행하다보면 엔티티의 필드가 기본형이 아닌 커스텀한 객체가 될 때가 있습니다. 그게 엔티티를 관리하거나 비지니스 코드를 작성하기 쉽기 때문에 그렇게 하는 경우가 많았습니다. 예를 들면 아래의 '날씨 데이터 타입'이 있습니다. enum 인스턴스나 커스텀 클래스를 통해 관련있는 정보를 묶어놓고 내부 메서드를 활용하면 훨씬 사용하기 편해서 여기저기 자주 사용했습니다.

```java
@Getter
@AllArgsConstructor
public enum WeatherDataType {

    TEMP("온도", "Temp", "C"),
    RAIN("강수량", "Rain", "mm"),
    ;

    private final String desc;
    private final String code;
    private final String unit;
    
    ...
}
```

문제는, 이 enum 값이 DB에 저장될 때는 enum 클래스에 정의된 순서인 Ordinal(1,2,3...) 값이 들어가게 된다는 것입니다. 이는 그 값 자체로도 의미가 없으며, enum 변수들의 나열 순서를 바꾸게 되면 각 숫자의 의미가 달라지는 등 문제가 있었습니다.
 

# 해결
저는 이런 부분에 대해 Converter를 적극적으로 활용했습니다. 주로 code 값을 DB에 저장했고, DB에서 자바로 불러올 땐 code를 기반으로 다시 enum 혹은 참조형 자료형으로 가져오도록 했습니다. 

```java
@Converter
@Component
public class WeatherDataTypeConverter implements AttributeConverter<WeatherDataType, String> {


    @Override
    public String convertToDatabaseColumn(final WeatherDataType attribute) {
        return attribute.getCode();
    }

    @Override
    public WeatherDataType convertToEntityAttribute(final String dbData) {
        return WeatherDataType.of(dbData);
    }
}
```

