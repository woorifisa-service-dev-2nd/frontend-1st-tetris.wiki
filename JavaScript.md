# 1. 테트리스 보드 구현
### table 태그
- table 태그에 컬러 추가하는 방식
- html 태그에 하드코딩 하지 않고, javascript코드로 board를 만들도록함
```html
<table class="stage_container">
  <tbody class="stage">
       <tr>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
       </tr>

       <tr>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
         <td></td>
       </tr>
   </tbody>
</table>
```

```
// html
<table class="stage_container">
   <tbody class="stage"></tbody>
</table>
```
```javascript
// javascript
let ground = []
for (let i = 0; i < HEIGHT; i++) {
   ground.push('<tr>')
   for (let j = 0; j < WIDTH; j++) {
       ground.push('<td></td>')
   }
   ground.push('</tr>')
}
stage.innerHTML = ground.join('')
```

<br>

# 2. 블록 이동
### Keyboard Event
```javascript
document.addEventListener('keydown', (event) => {
    switch (event.key) {
        case 'ArrowRight':
            moveBlock('m', 1) // 방향을 이동시키는 moveBlock 함수에 방향 전달
            break
        case 'ArrowLeft':
            moveBlock('m', -1)
            break
        case 'ArrowDown':
            moveBlock('n', 1)
            break
        case 'ArrowUp':
            changeDirection()
            break
        case ' ':
            dropBlock()
            break
        default:
            break
    }
})
```

## setInterval, clearInterval
- setInterval : 지정된 시간마다 함수를 반복적으로 호출할 수 있는 함수
- clearInterval : 각 Interval을 고유하게 식별할 수 있는 ID를 반환하므로 clearInterval함수를 호출하여 제거해줌
```javascript
clearInterval(downInterval) // 호출된 함수 제거
downInterval = setInterval(callback함수, DURATION) // callback함수 반복 호출
```

## 객체리터럴 선언
- 객체리터럴을 사용 이유 : 변경이 필요한 값을 정의 및 저장해놓기 위함
```javascript
blockInfo = {
     type: next, // block 타입 
     direction: 0, // 방향
     n: 0, // 좌표의 y축
     m: 3 // 좌표의 x축
};
```

## spread 연산자
- blockInfo 객체의 값을 새로운 객체에 복사하는 역할
```javascript
movingBlock = { ...blockInfo }
```
- 사용 이유
: 코드를 간결하게 작성하기 위함
```javascript
blockInfo = {
     type: next,
     direction: 0,
     n: 0,
     m: 3
};

// spread 연산자를 사용하지 않았다면?
movingBlock = {
   type: blockInfo.type,
   direction: blockInfo.direction,
   n: blockInfo.n,
   m: blockInfo.m
}
```


## classList
- Element의 클래스 목록에 접근하는 방법
- 사용이유 : 클래스를 동적으로 추가해주기 위함
- 사용 메서드 : `add`, `remove`
```javascript
const stage = document.querySelector('.stage')

const { type, direction, n, m } = movingBlock

const target = stage.childNodes[x].childNodes[y] // table에서 movingBlock의 위치지정

target.classList.add(type, 'moving') // 해당 블록의 moving 클래스를 추가함으로써 css 변경되도록함
target.classList.remove(type, 'moving') // 해당 블록의 moving 클래스를 제거함으로써 css 변경되도록함
```