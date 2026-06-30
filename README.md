const fs = require("fs");

const content = `@echo off
echo Hello from install.cmd!
pause
`;

fs.writeFileSync("install.cmd", content);

console.log("install.cmd created.");
