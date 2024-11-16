# Option. 특정 값을 참조하여 로직 적용하는 예시.
```
const ARROW_COLOR = "arrowColor"
let option_arrow_color = "white"
/**
 * @method 1234n6789 에 해당하는 화살표 색상 옵션값 초기화
 * @see 
 */
function initArrowColorOption(){
    $('[type=radio][name="'+ARROW_COLOR+'"]').on('change', function (){
        option_arrow_color = $(this).val()
        setOptionCookie(ARROW_COLOR,option_arrow_color)
        setArrowTable(getArrowTableTable()[option_arrow_color])

        // 옵션 변환후 재 변환
        const commandParaResult = processCommandPara();
        executeDraw(commandParaResult)
    })
    option_arrow_color = getOptionInitValue(ARROW_COLOR,"white")
    setArrowColor(option_arrow_color)
    setOptionCookie(ARROW_COLOR,option_arrow_color)
}

/**
 * @see 화살표 색상 옵션 값 얻는 함수
 * @returns 
 */
function getArrowColor(){
    content = 'input[name="'+ARROW_COLOR+'"]:checked'
    return document.querySelector(content).value
}

/**
 * @see 화살표 색상 옵션 값 설정하는 함수
 * @param {String} option_arrow_color 
 */
function setArrowColor(option_arrow_color){
    setArrowTable(getArrowTableTable()[option_arrow_color])
    $('input[name='+ARROW_COLOR+']:input[value="'+option_arrow_color+'"]').attr("checked", true);	// 선택	
}

```