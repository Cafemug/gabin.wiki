## 저는 flask 프레임워크를 이용해서 백엔드를 구성하였습니다
## model.py에서 peewee 모듈을 써서 SqliteDatabase로 db 파일을 불러왔습니다
## 노트에
###   user = ForeignKeyField(User, related_name='notes')
###    last_edit = DateTimeField(default=datetime.now)
###    title = TextField(null = True)
###    body = TextField(null = True)
###    image = TextField(null = True)
###    public_id = CharField(null = True, max_length=8)
###    hidden = BooleanField(default = False)
## 이렇게 이미지 내용 시간 등등 내용이 포함되게 만들었습니다.
## 여기에 저장을 해놔서 껐다 켜도 그 계정이 남아있습니다.