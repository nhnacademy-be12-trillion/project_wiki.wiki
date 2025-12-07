## 결론
swagger 쓰기로 함.

## swagger의 단점으로 Restdocs를 사용할려고 함.

처음에는 어차피 TestCode를 작성해야하고, restDocs가 문서를 자동화해줄수 있다는 이야기를 들어서, restDocs를 사용할려고 했다.

그리고 Swagger의 최대 단점인 코드가 api 문서 스펙을 침범, 특히 코드가 문서관련 어노테이션이 많을 때 상당히 불편한 편이다.

~~~
@GetMapping("/gets")
@Operation(summary = "Get member profile")
@ApiResponses(value = { @ApiResponse(responseCode = "200", description = "성공", content = {@Content(schema = @Schema(implementation = Keyword.class))}),
@ApiResponse(responseCode = "404", description = "검색결과 없음.")})
@Tag(name = "Address", description = "행안부 주소검색 api에 keyword 검색기능을 제공 <br>" 
            "행안부 주소검색 api에 keyword 검색기능을 제공 <br>" +
            "qkqhdi")
    public ResponseEntity<String> clientGetMethod(
    
    .... 이하 생략 ....
~~~

## 하지만 restDocs도 딱히 다르지 않음.

~~~
  mockMvc.perform(RestDocumentationRequestBuilders.get("/admin/policies"))
                .andExpect(status().isOk())
                .andDo(document("coupon-policys/not-empty"
                                , responseFields(
                                        fieldWithPath("[]").description("쿠폰 정책들"),
                                fieldWithPath("[].id").description("쿠폰정책 id"),
                                fieldWithPath("[].name").description("쿠폰정책 이름"),
                                fieldWithPath("[].discountValue").description("할인값/할인 타입이 FIXED_AMOUNT이면 금액할인/RATE이면 할인율"),
                                fieldWithPath("[].couponDiscountType").description("FIXED_AMOUNT이면 금액할인/RATE이면 할인율"),
                                fieldWithPath("[].minOrderPrice").description("최소 주문금액"),
                                fieldWithPath("[].maxDiscountPrice").description("최대 할인금액")
                                ))
                );
~~~
컨트롤러에 침범하지 않을뿐, 문서는 쓰긴 해야한다. 또한 해당 테스트 코드로 생성된 문서를 필요에 맞게 조합을 해야하는 데 일을 두번 하는 느낌을 받았다.

## swagger의 단점을 나름 극복한 코드방식도 찾음.

인터페이스를 사용하면 나름 api문서랑 코드구현과 분리할 수 있었다.
[예시](https://github.com/woowacourse-teams/2025-coffee-shout/blob/be/dev/backend/src/main/java/coffeeshout/room/ui/RoomApi.java)

이렇게 인터페이스를 구현하고, 구현체를 컨트롤러에 매핑하면 됨.

## swagger를 쓰기로 함.

이러한 내용들 덕에 swagger를 선택함.
