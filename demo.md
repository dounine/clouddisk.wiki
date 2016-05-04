> **文件列表(file list)**
>> 
```
final LoginUserToken loginUserToken = new **;//帐号(account)
final FileListParser fileListParser = new FileListParser(loginUserToken);
final FileListParameter fileListParameter = new FileListParameter();
fileListParameter.setOrder(Order.DESC);//排序(order by)
fileListParameter.setPage(0);//分页,从第几页开始
fileListParameter.setPage_size(300);//最大显示条数
fileListParameter.setPath("/");//显示目标文件夹
final FileList fileList = fileListParser.parse(fileListParameter);
LOGGER.info(fileList.toString());
```

> **文件移动(file move)**
>>
```
final FileMoveParser fileMoveParser = new FileMoveParser(loginUserToken);
final FileMoveParameter fileMoveParameter = new FileMoveParameter();
fileMoveParameter.getMoveFiles().add("/a/");//需要移动的文件或文件夹
fileMoveParameter.setNewPath("/test/");//目标文件
final FileMove fileMove = fileMoveParser.parse(fileMoveParameter);
```

> **文件删除(file recycle)**
>>
```
final FileRecycleParser fileRecycleParser = new FileRecycleParser(loginUserToken);
final FileRecycleParameter fileRecycleParameter = new FileRecycleParameter();
fileRecycleParameter.getPath().add("/lake/现有功能.xlsx");//需要删除的文件
fileRecycleParameter.getPath().add("/lake/lake2/");//...
final FileRecycle fileRecycle = fileRecycleParser.parse(fileRecycleParameter);
```

> **文件更名(file rename)**
>>
```
final FileRenameParser fileRenameParser = new FileRenameParser(loginUserToken);
final FileRenameParameter fileRenameParameter = new FileRenameParameter();
fileRenameParameter.setPath("/lake/lake3/");//原文件夹或文件
fileRenameParameter.setNid("14575078756171719");//文件nid
fileRenameParameter.setNewpath("lake2/");//新文件夹或文件
final FileRename fileRename = fileRenameParser.parse(fileRenameParameter);
```

> **文件版本回滚**
>>
```
final FileHistoryParser fileHistoryParser = new FileHistoryParser(loginUserToken);
final FileHistoryParameter fileHistoryParameter = new FileHistoryParameter();
fileHistoryParameter.setHis_nid("14502383266144986");
fileHistoryParameter.setNid("14502383266144986");
fileHistoryParameter.setStart("0");
fileHistoryParameter.setNum("300");
fileHistoryParameter.setSource(StringUtils.EMPTY);
final FileHistory fileHistory = fileHistoryParser.parse(fileHistoryParameter);
```
```
final FileRestoreParser fileRestoreParser = new FileRestoreParser(loginUserToken);
final FileRestoreParameter fileRestoreParameter = new FileRestoreParameter();
fileRestoreParameter.setNid("14502383266144986");//回滚的文件id
fileRestoreParameter.setId("56e1395daf263c86518be190");//回滚的版本号id
final FileRestore fileRestore = fileRestoreParser.parse(fileRestoreParameter);
```

> **获取文件信息**
>>
```
final FileInfoParser fileInfoParser = new FileInfoParser(loginUserToken);
final FileInfoParameter fileInfoParameter = new FileInfoParameter();
fileInfoParameter.setFilePath("/lake/my.xlsx");
final FileInfo fileInfo = fileInfoParser.parse(fileInfoParameter);
```

> **文件搜索**
>>
```
final FileSearchParser fileSearchParser = new FileSearchParser(loginUserToken);
final FileSearchParameter fileSearchParameter = new FileSearchParameter();
fileSearchParameter.setKey("lake");
fileSearchParameter.setPage(0);
fileSearchParameter.setPage_size(50);
final FileSearch fileSearch = fileSearchParser.parse(fileSearchParameter);
```

> **操作历史**
>>
```
final FileTrendsListParser fileTrendsListParser = new FileTrendsListParser(loginUserToken);
final FileTrendsList fileTrendsList = fileTrendsListParser.parse();
```

> **检查文件是否存在**
>>
```
final FileExistParser fileExistParser = new FileExistParser(loginUserToken);
final FileExistParameter fileExistParameter = new FileExistParameter();
fileExistParameter.setDir("/");
final List<String> fnames = new ArrayList<>();
fnames.add(""/lake/my.txt"");
fileExistParameter.setFnames(fnames);
final FileExist fileExist = fileExistParser.parse(fileExistParameter);
```

> **文件夹创建**
>>
```
final FileCreateParser fileCreateParser = new FileCreateParser(loginUserToken);
final FileCreateParameter fileCreateParameter = new FileCreateParameter();
fileCreateParameter.setPath("/lake/fold");
final FileCreate fileCreate = fileCreateParser.parse(fileCreateParameter);
```

> **获取用户授权token**
>>
```
final AuthTokenParser authTokenParse = new AuthTokenParser(loginUserToken);
final AuthToken authToken = authTokenParse.parse();
```

> **文件上传(但不提交到云盘中,方便做事务提交)**
>>
```
final FileUploadParser fileUploadParser = new FileUploadParser(loginUserToken);
final FileUploadParameter fileUploadParameter = new FileUploadParameter();
fileUploadParameter.setPath("/");
fileUploadParameter.setUploadFile(new File("/root/my.txt"));
final FileUpload fileUpload = fileUploadParser.parse(fileUploadParameter);
```

> **文件上传(并保存到云盘中)**
>>
```
final FileUploadParser fileUploadParser = new FileUploadParser(loginUserToken);
final FileUploadParameter fileUploadParameter = new FileUploadParameter();
fileUploadParameter.setPath("/");
fileUploadParameter.setUploadFile(new File("/Users/my.txt"));
final FileUpload fileUpload = fileUploadParser.parse(fileUploadParameter);
```
```
final FileAddFileParser fileAddParser = new FileAddFileParser();
fileAddParser.dataSmooth(fileUploadParser);// 数据平滑
FileAddFileParameter fileAddParameter = new FileAddFileParameter();
fileAddParameter.setTk(fileUpload.getData().getTk());
final FileAddFile fileAdd = fileAddParser.parse(fileAddParameter);
```

> **文件下载(下载位置存放在设置的用户文件夹下的`downloads`)**
>>
```
final FileDownloadAddressParser fileDownloadAddressParser = new FileDownloadAddressParser(loginUserToken);
final FileDownloadAddressParameter fileDownloadAddressParameter = new FileDownloadAddressParameter();
fileDownloadAddressParameter.setFname("/root/user.xlsx");
fileDownloadAddressParameter.setNid("14576185026173704");//文件nid
final FileDownloadAddress fileDownloadAddress = fileDownloadAddressParser.parse(fileDownloadAddressParameter);
```
```
final FileDownloadFileParser fileDownloadFileParser = new FileDownloadFileParser();
fileDownloadFileParser.dataSmooth(fileDownloadAddressParser);
FileDownloadFileParameter fileDownloadFileParameter = new FileDownloadFileParameter();
fileDownloadFileParameter.setDownloadPath(fileDownloadAddress.getData().getDownload_url());
fileDownloadFileParameter.setFileName(fileDownloadAddressParameter.getFname());
final FileDownloadFile fileDownloadFile = fileDownloadFileParser.parse(fileDownloadFileParameter);
```

> **用户签到(领取空间)**
>>
```
final UserSigninParser userSigninParser = new UserSigninParser(loginUserToken);
final UserSignin userSignin = userSigninParser.parse();
```

> **获取用户信息**
>>
```
final UserInfoParser userInfoParser = new UserInfoParser(loginUserToken);
final UserInfo userInfo = userInfoParser.parse();
```

> **获取用户空间信息**
>>
```
final UserSizeParser userSizeParser = new UserSizeParser(loginUserToken);
final UserSize userSize = userSizeParser.parse();
```

> **登录(此方法一般不用自己调用,clouddisk会自动检测用户是否需要登录自动执行)**
>>
```
final LoginParser loginParser = new LoginParser(loginUserToken);
final Captcha captcha = loginParser.getDependResult(Captcha.class);
final LoginParameter loginParameter = new LoginParameter();
if (captcha.getCaptchaFlag()) {
	final PassportParser passportParser = new PassportParser();
	passportParser.dataSmooth(loginParser);
	final PassportParameter passportParameter = new PassportParameter();
	passportParameter.setUri(captcha.getCaptchaUrl());
	passportParser.parse(passportParameter);
	System.out.print("请输入验证码:");
	final Scanner scanner = new Scanner(System.in);
	String captchaValue = scanner.nextLine().trim();
	scanner.close();
	loginParameter.setCaptchaValue(captchaValue);
	loginParser.dataSmooth(passportParser);// 数据平滑
}
final UserTokenParser userTokenParser = new UserTokenParser();
userTokenParser.dataSmooth(loginParser);// 数据平滑
final UserToken userToken = userTokenParser.parse();
loginParameter.setToken(userToken.getToken());
```
```
final Login login = loginParser.parse(loginParameter);
LOGGER.info(login.toString());
```