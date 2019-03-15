Welcome to the CameraPlugin wiki!

# 1. 本CameraKit已经集成了一套Ui，暂时使用Fragment的方式集成到页面上
  CameraFragment cameraFragment = new CameraFragment();
# 2. 本相机插件分拍照模式和拍视频模式
  ## 拍照：
cameraFragment.setCameraType(CameraFragment.CAMERA_TYPE_IMAGE);
 ## 拍视频：
cameraFragment.setCameraType(CameraFragment.CAMERA_TYPE_VIDEO);
1. 视频可以设置视频最低时长和视频质量
* cameraFragment.setVideoQuality(int videoQuality);
* 具体参数：
* public static final int VIDEO_QUALITY_480P = 0;
*         public static final int VIDEO_QUALITY_720P = 1;
*         public static final int VIDEO_QUALITY_1080P = 2;
*         public static final int VIDEO_QUALITY_2160P = 3;
*         public static final int VIDEO_QUALITY_HIGHEST = 4;
*         public static final int VIDEO_QUALITY_LOWEST = 5;
*         public static final int VIDEO_QUALITY_QVGA = 6;
2. 视频可以设置视频最低时长和视频质量
* cameraFragment.setVideoDuration(int VideoDuration); 单位：秒
# 3.设置保存路径
cameraFragment.setResultDir(String resultDir);
建议进入相机前验证文件读写权限，否则容易报错
# 4.获取拍摄结果
* implements CameraFragment.CameraKitResultListener接口
* 重写接口方法
*         void onGetPicture(byte[] jpeg);
*         void onGetVideo(String mVideoPath,String thumbnailPath);
*         void onGetVideoList(ArrayList mVideoPath, ArrayList thumbnailPath);
*         void onCameraExit();
# 5.本相机提供暗拍模式，按下暗拍模式后相机会被一层黑色覆盖，造成一种锁屏的效果，此时想要拍照可以监听音量键
* public boolean onKeyDown(int keyCode, KeyEvent event) {
*         if (keyCode == KeyEvent.KEYCODE_BACK) {
*             cameraFragment.exitPage();
*             return true;
*         } else if(keyCode == KeyEvent.KEYCODE_VOLUME_DOWN){//音量-
*             if(cameraType.equals(PHOTO_TYPE)) {
*                 if (event.getAction() == KeyEvent.ACTION_DOWN) {
*                     event.startTracking();
*                     if (event.getRepeatCount() == 0) {
*                         cameraFragment.capturePhoto();
*                     }
*                 }
*                 return true;
*             }
*         } else if(keyCode == KeyEvent.KEYCODE_VOLUME_UP){//音量+
*             if(cameraType.equals(PHOTO_TYPE)) {
*                 if (event.getAction() == KeyEvent.ACTION_DOWN) {
*                     event.startTracking();
*                     if (event.getRepeatCount() == 0) {
*                         cameraFragment.capturePhoto();
*                     }
*                 }
*                 return true;
*             }
*         }
*         return super.onKeyDown(keyCode, event);
*     }