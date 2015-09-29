### Ruby particularities

- No type checking
  - [Do not need intermediary step checking that code compiles when changing type of objects in tests](https://github.com/alvarobp/tdd-by-example/commit/d42cf8ecd3af19c47f5cb5340aaa4c16e5ea068d)
  - [Prevent showing internal classes we expect to have in our test](https://github.com/alvarobp/tdd-by-example/commit/e328252377f1dd7c30c3dc73b74da6bb53574608)
- Duck typing
  - [Test how object behaves regardless of type](https://github.com/alvarobp/tdd-by-example/commit/d1a7fe836a7481dbf7d2302b25966402d21b22cc)
- [Protected methods for implementing equality](https://github.com/alvarobp/tdd-by-example/commit/8a65d97f3dcd3419b1bff91637c1c676170b653f)
- [Abstract-like methods](https://github.com/alvarobp/tdd-by-example/commit/a4eed128186ca55e1b04775a6c5adf13e3000019)
- No interfaces
  - [Do not allow us to fake type of an object expected in tests](https://github.com/alvarobp/tdd-by-example/commit/2aed5f225f8b3028f8f55de07da8426c8b066ce4)
  - But [We can express them through module/inheritance](https://github.com/alvarobp/tdd-by-example/commit/97a6f860893946cefd9bf1ddcb448aa57312688d)
- [protected methods cannot be accessed in same package/module](https://github.com/alvarobp/tdd-by-example/commit/8ff59b6b308a25cf122c51c52ee347486cc56349)
  - This in Ruby could mean a possible future refactor. I've kept that in my list.
- [Array in Ruby compares elements](https://github.com/alvarobp/tdd-by-example/commit/a26864253e77f2e52e56fd789b77849a96cd738e)
- [No private classes](https://github.com/alvarobp/tdd-by-example/commit/a26864253e77f2e52e56fd789b77849a96cd738e)
- [Faking hash with zero does not work](https://github.com/alvarobp/tdd-by-example/commit/a26864253e77f2e52e56fd789b77849a96cd738e)
- No built-in assert method:
  - [https://github.com/alvarobp/tdd-by-example/commit/40bf3ecddabaf8507ceba92e1c28e296c14bfb0c](https://github.com/alvarobp/tdd-by-example/commit/40bf3ecddabaf8507ceba92e1c28e296c14bfb0c)
  - [https://github.com/alvarobp/tdd-by-example/commit/87ac4863483bd7a3ba90b64a7e3be578a36fb9db](https://github.com/alvarobp/tdd-by-example/commit/87ac4863483bd7a3ba90b64a7e3be578a36fb9db)
