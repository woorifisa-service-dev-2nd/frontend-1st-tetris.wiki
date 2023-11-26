# Board 구현
### table 태그 사용
- table 태그에 컬러 추가하는 방식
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

```javascript
// html
<table class="stage_container">
   <tbody class="stage"></tbody>
</table>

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

### Keyboard Event
```javascript

document.addEventListener('keydown', (event) => {
    switch (event.key) {
        case 'ArrowRight':
            moveBlock('m', 1)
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

## 객체리터럴
```javascript
blockInfo = {
        type: next,
        direction: 0,
        n: 0,
        m: 3
    };
```

## spread 연산자
```javascript
movingBlock = { ...blockInfo }
```

## classList