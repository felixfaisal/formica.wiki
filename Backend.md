# Discord Auth Flow 

<p align="center">
    <img style="margin: 0 0 0 60px" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4430fbfa-2d6f-4ef7-bebd-8a87019415ae/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210806%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210806T051023Z&X-Amz-Expires=86400&X-Amz-Signature=3a8fa2a8a7d14ce98ddc249499bbe7c7566528329bd75f54918095f6bb2772ce&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" alt="formica banner"/>
</p>

Django is responsible for interacting with Discord to authenticate user by using Discord oauth2. This way we avoid the frontend to do any sort of authentication which can lead to leaking of auth tokens or important environment variables. 

# Route Tables 