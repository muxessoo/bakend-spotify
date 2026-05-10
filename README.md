this docs file contain only backend where only artist can upload song , user can opnen postman then select post and send 
localhost:3000/api/auth/register
{
    "username":"test_2username",
    "email":"test_2@test.com",
    "password":"test",
    "role":"artist"
}
then can remove role and artist and send again
localhost:3000/api/auth/login
{
    "email":"test@test.com",
    "password":"test"
}
localhost:3000/api/music/upload
upload music in form data with title
for creating post use raw
localhost:3000/api/music/album
{
    "title":"test_album_1",
    "musics":["6a00a188c417a9192d867cf6","6a00ab1cc417a9192d867cf7"]
}

then, select get method in postman
localhost:3000/api/music
enter send to get all the music
for getting album use get
localhost:3000/api/music/albums/6a00ab6cc417a9192d867cf8
enter send!!



for logout select post 
localhost:3000/api/auth/logout
enter send!!