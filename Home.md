# Welcome to the Libft wiki!
> LIBFT는 42에서 필요한 라이브러리를 직접 구현한 프로젝트입니다.

작성한 함수가 어떤 역할을 했었는지, 시간이 지나면 자꾸 까먹어서 다시 확인할 용도로 작성되었습니다.

Coding convention은 42의 convention을 따라 작성되었으며, [*Libftest*](https://github.com/jtoty/Libftest)를 통해 테스트하였습니다.

라이브러리가 무엇이고 왜 사용하는지에 대한 이해가 필요하시면 [*라이브러리 만들기*](https://www.joinc.co.kr/w/Site/C/Documents/Make_Library)를 참고해주세요.

구성은 42의 Libft 프로젝트를 따르며, 아래와 같습니다.
## Contents


## Issues and pull requests
아직 학습하는 단계이기 때문에, 잘못된 이해 혹은 잘못된 코드가 작성되었을 수도 있습니다.
이런 문제들을 발견하셨다면, 그냥 지나치지 마시고, 코린이를 위해, 이슈 혹은 풀 리퀘스트를 날려주시면 정말 감사하겠습니다. :kissing_heart::kissing_heart::kissing_heart::kissing_heart:

## Getting started
1. Libft 프로젝트를 클론합니다.
    > git clone https://github.com/kohyounghwan/Libft.git
2. make 명령어를 통해 정적 라이브러리를 생성합니다. Libft.a
    >make

Part 1 - libc finctions는 OS X의 BSD libc를 기준으로 작성되었습니다.
Part 2 - Additional functions는 libc에는 없지만, 유용한 함수들입니다.
모든 테스트는 [libftest](https://github.com/jtoty/Libftest)로 unit test를 수행하였습니다.

라이브러리에 함수들이 계속 추가될 수 있습니다.



MAKEFILE

Part 1 - Libc functions
ft_memset

ft_bzero
ft_memcpy
ft_memccpy
ft_memmove
ft_memchr
ft_memcmp
#### ft_strlen
### ft_strlcpy
### ft_strlcat
### ft_strchr
### ft_strrchr
### ft_strnstr
### ft_strncmp
### ft_atoi
### ft_isalpha
### ft_isdigit
### ft_isalnum
### ft_isascii
### ft_isprint
### ft_toupper
### ft_tolower
## Part 2 - Additional functions
## BONUS
## EXTRA