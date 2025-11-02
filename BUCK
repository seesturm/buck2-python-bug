genrule(
  name = "alpha",
  out = "alpha.txt",
  bash = "$(exe :run) $OUT",
)

python_binary(
  name = "run",
  main = "run.py",
)
