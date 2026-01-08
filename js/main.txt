function generateNumericCode(length) {
  let code = '';
  for (let i = 0; i < length; i++) {
    code += Math.floor(Math.random() * 10);
  }
  return code;
}

console.log(generateNumericCode(4)); // 4 xonali
console.log(generateNumericCode(8)); // 8 xonali
