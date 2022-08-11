# IAC Challenge

Inside the SSM parameter store there is a parameter called `unb-ifood-card`. This value is base64 encoded with a message inside.

The first person to create a terraform code using the terraform components `data` and `output` to get the value, do a base64 decode, and show it to me will get the award.

Good luck!

### Tip

- There is a helper inside `Makefile` called `sensitive`, you can use it by typing: `make sensitive`