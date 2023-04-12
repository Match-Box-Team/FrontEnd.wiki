## 설치  
`npx create-react-app my-app --template typescript`  

**백엔드와 사용하는 포트가 3000으로 똑같기에 package.json의 scripts의 start 부분을 아래와 같이 수정**  
"start": "export PORT=4000 && react-scripts start"  