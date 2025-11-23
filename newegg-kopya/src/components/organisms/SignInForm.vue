<template>
  <div class="login-box">
    <h2 class="form-title">Sign In</h2>
    
    <div class="input-group">
      <input type="email" placeholder="Email Address" class="form-input" />
    </div>

    <button class="btn btn-primary">SIGN IN</button>
    <button class="btn btn-secondary">GET ONE-TIME SIGN IN CODE</button>

    <div class="links">
      <a href="#" class="link-blue">What's the One-Time Code?</a>
      <div class="signup-text">
        New to Newegg? <a href="#" class="link-bold">Sign Up</a>
      </div>
    </div>

    <div class="divider">
      <span class="line"></span>
      <span class="or-text">OR</span>
      <span class="line"></span>
    </div>

    <button class="btn btn-social">
      <span class="google-icon">G</span> SIGN IN WITH GOOGLE
    </button>
    <button class="btn btn-social">
      <span class="apple-icon"></span> SIGN IN WITH APPLE
    </button>

  </div>
</template>

<style scoped>
.login-box {
  background: white;
  width: 100%;
  max-width: 380px;
  padding: 30px;
  margin: 0 auto;
  text-align: center;
  font-family: 'Open Sans', sans-serif;
}

.form-title {
  font-size: 24px;
  margin-bottom: 20px;
  color: #333;
}

.input-group {
  margin-bottom: 15px;
}

.form-input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box; /* Padding taşmasını engeller */
}

.btn {
  width: 100%;
  padding: 12px;
  margin-bottom: 10px;
  border-radius: 4px;
  font-weight: bold;
  font-size: 13px;
  cursor: pointer;
  text-transform: uppercase;
}

.btn-primary {
  background-color: #ff9c00; /* Newegg Login Turuncusu */
  border: 1px solid #e58c00;
  color: #333;
  background-image: linear-gradient(to bottom, #ffce00, #ff9c00);
}
.btn-primary:hover {
  background-image: linear-gradient(to bottom, #ffdb4d, #ffb84d);
}

.btn-secondary {
  background-color: white;
  border: 1px solid #0056b3;
  color: #333;
}
.btn-secondary:hover {
  background-color: #f4f9ff;
}

.links {
  margin: 15px 0;
  font-size: 13px;
}

.link-blue {
  color: #555;
  text-decoration: underline;
}

.signup-text {
  margin-top: 10px;
  color: #333;
}

.link-bold {
  font-weight: bold;
  color: #333;
  text-decoration: underline;
}

/* OR Ayırıcı */
.divider {
  display: flex;
  align-items: center;
  margin: 20px 0;
  color: #999;
  font-size: 12px;
}
.line {
  flex: 1;
  height: 1px;
  background-color: #e0e0e0;
}
.or-text {
  padding: 0 10px;
}

/* Sosyal Butonlar */
.btn-social {
  background-color: white;
  border: 1px solid #0056b3;
  color: #333;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}
.google-icon {
  font-weight: bold;
  color: #4285F4;
  font-size: 18px;
}
.apple-icon {
  font-size: 18px;
}
</style>