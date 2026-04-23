使用（傅里叶特征描述子）和（Hu不变矩）作为特征 通过训练手势识别数据集 建立基于matlab手势识别检测gui  识别图片及视频的手势判断
@[toc]
Matlab 手势识别 GUI 可以识别图片和视频中的手势
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c53cc1a1d3cd4d3abf74b8eebc628d3f.png)

建立流程及实现目标：
1. 图片或者实时视频
2. 图像分割，进行手势区域的分割，得到分割结果的二值图
（基于kmeans分割 + 基于肤色分割）
3. 图像去噪，形态学处理，去除小对象
4. 边缘检测，轮廓检测，凸包提取
sobel ，prewitt，roberts，log，canny
5. 进行图像特征的计算，与模板库中的图像特征进行对比，得到分类结果。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f9f080a7ade24a67b20c1cd4475e512f.png)

使用 傅里叶特征描述子 及 Hu不变矩  作为特征，具有旋转平移不变性

构建一个基于 MATLAB 的手势识别 GUI 系统，可以按照以下步骤进行。这个系统将处理图片和实时视频中的手势，并使用傅里叶特征描述子和 Hu 不变矩作为图像特征进行分类。![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1041769ae24b4d2cbacb371e960410a3.png)
完善图像去噪的实现，并将其整合到整个手势识别系统中。以下是详细的 MATLAB 代码示例，包括图像去噪、边缘检测等步骤。

### **3.3 核心算法——图像去噪**

#### **函数定义：`denoise.m`**
```matlab
function [pic_cut] = denoise(pic)
    % 图像去噪

    % 使用形态学处理去除小区域
    IM = bwareaopen(pic, round(1/20 * numel(pic))); % 去除包含像素点少的白色区域
    
    % 定义结构元素（圆形）
    se = strel('disk', round(numel(IM) / 15000));
    
    % 开操作（腐蚀后膨胀）
    IM = imopen(IM, se);
    
    % 再次使用 bwareaopen 去除小区域
    IM = bwareaopen(IM, round(1/20 * numel(IM)));
    
    % 平滑滤波
    fspecial_filter = fspecial('average', [5, 5]);
    pic_cut = imfilter(IM, fspecial_filter);

end
```

### **4. 边缘检测与轮廓提取**

#### **函数定义：`detectEdges.m`**
```matlab
function edges = detectEdges(pic_cut, edgeType)
    % 边缘检测

    switch edgeType
        case 'Sobel'
            edges = edge(pic_cut, 'sobel');
        case 'Prewitt'
            edges = edge(pic_cut, 'prewitt');
        case 'Roberts'
            edges = edge(pic_cut, 'roberts');
        case 'LoG'
            edges = edge(pic_cut, 'log');
        case 'Canny'
            edges = edge(pic_cut, 'canny');
        otherwise
            error('Invalid edge detection type');
    end

    % 提取轮廓和凸包
    contours = bwboundaries(edges);
    convexHull = poly2mask(contours{1}(:, 2), contours{1}(:, 1), size(edges, 1), size(edges, 2));

    % 显示结果
    figure;
    subplot(1, 2, 1);
    imshow(edges);
    title('Edge Image');

    subplot(1, 2, 2);
    imshow(convexHull);
    title('Convex Hull');
end
```

### **5. 整合到 GUI 系统**

#### **GUI 主程序：`main_gui.m`**
```matlab
function main_gui()
    % 创建 GUI 界面
    fig = uifigure('Name', 'Gesture Recognition System');
    axRealTimeImage = uiaxes(fig, 'Position', [50, 50, 200, 200]);
    axDenoisedImage = uiaxes(fig, 'Position', [300, 50, 200, 200]);
    axEdgeImage = uiaxes(fig, 'Position', [550, 50, 200, 200]);

    % 按钮
    btnDenoise = uibutton(fig, 'push', 'Text', '去噪处理', 'Position', [50, 300, 100, 30], 'ButtonPushedFcn', @(btn,event) denoiseCallback(axRealTimeImage, axDenoisedImage));
    btnEdgeDetection = uibutton(fig, 'push', 'Text', '边缘检测', 'Position', [300, 300, 100, 30], 'ButtonPushedFcn', @(btn,event) edgeDetectionCallback(axDenoisedImage, axEdgeImage));

    % 下拉菜单
    edgeDetectionMenu = uidropdown(fig, 'Items', {'Sobel', 'Prewitt', 'Roberts', 'LoG', 'Canny'}, 'Position', [300, 350, 100, 30]);

    % 显示实时图像
    img = imread('hand.jpg'); % 替换为实际图像路径
    imshow(img, 'Parent', axRealTimeImage);
end

function denoiseCallback(axRealTimeImage, axDenoisedImage)
    % 获取原始图像
    img = getimage(axRealTimeImage);
    bw = rgb2gray(img); % 转为灰度图

    % 去噪处理
    pic_cut = denoise(bw);

    % 显示去噪后的图像
    imshow(pic_cut, 'Parent', axDenoisedImage);
end

function edgeDetectionCallback(axDenoisedImage, axEdgeImage)
    % 获取去噪后的图像
    pic_cut = getimage(axDenoisedImage);

    % 获取选择的边缘检测类型
    edgeType = edgeDetectionMenu.Value;

    % 边缘检测
    edges = detectEdges(pic_cut, edgeType);

    % 显示边缘检测结果
    imshow(edges, 'Parent', axEdgeImage);
end
```



### **1. 创建 GUI 界面**
首先，使用 MATLAB 的 GUIDE 工具创建一个图形用户界面（GUI），包含必要的按钮、下拉菜单和显示区域。

```matlab
% 创建一个新的 GUI 文件
guide('new')
```

在设计视图中添加以下组件：
- 按钮：监测图像、捕捉图像、打开图片、去噪处理、边缘检测、特征提取、识别结果、添加到模板库。
- 下拉菜单：选择分割算法（K-means 分割、肤色分割）和边缘检测算子（Sobel、Prewitt、Roberts、LoG、Canny）。
- 显示区域：实时图像、捕捉图像、手势分割图像、去噪图像、轮廓图像、特征值、识别结果。

### **2. 图像获取与预处理**

#### **2.1 获取图像**
从摄像头或文件读取图像。

```matlab
function getImage(hObject, eventdata, handles)
    % 从摄像头获取实时图像
    if strcmp(get(hObject, 'String'), '监测图像')
        vid = videoinput('winvideo', 1);
        set(vid, 'FramesPerTrigger', 1);
        start(vid);
        img = getsnapshot(vid);
        stop(vid);
        delete(vid);
    else % 从文件读取图像
        [filename, pathname] = uigetfile({'*.jpg;*.png;*.bmp', 'Image Files (*.jpg;*.png;*.bmp)'}, 'Select an Image');
        if isequal(filename, 0) || isequal(pathname, 0)
            return;
        end
        img = imread(fullfile(pathname, filename));
    end

    % 显示原始图像
    axes(handles.axRealTimeImage);
    imshow(img);
    guidata(hObject, handles);
end
```

#### **2.2 手势区域分割**
使用 K-means 和肤色分割方法对图像进行分割。

```matlab
function segmentHand(hObject, eventdata, handles)
    img = getimage(handles.axRealTimeImage);

    % 使用 K-means 分割
    if strcmp(get(hObject, 'String'), 'K-means分割算法')
        imgGray = rgb2gray(img);
        imgDouble = im2double(imgGray);
        imgVector = reshape(imgDouble, [], 1);
        idx = kmeans(imgVector, 2);
        bw = reshape(idx == 1, size(imgGray));
    else % 使用肤色分割
        imgHSV = rgb2hsv(img);
        skinMask = (imgHSV(:, :, 1) > 0.05) & (imgHSV(:, :, 1) < 0.7) & (imgHSV(:, :, 2) > 0.15) & (imgHSV(:, :, 3) > 0.2);
        bw = imbinarize(skinMask);
    end

    % 显示分割结果
    axes(handles.axSegmentedImage);
    imshow(bw);
    guidata(hObject, handles);
end
```

### **3. 图像去噪与形态学处理**

```matlab
function denoiseImage(hObject, eventdata, handles)
    bw = getimage(handles.axSegmentedImage);
    se = strel('disk', 2);
    bw = imopen(bw, se);
    bw = bwareaopen(bw, 50); % 去除小对象

    % 显示去噪结果
    axes(handles.axDenoisedImage);
    imshow(bw);
    guidata(hObject, handles);
end
```

### **4. 边缘检测与轮廓提取**

```matlab
function detectEdges(hObject, eventdata, handles)
    bw = getimage(handles.axDenoisedImage);
    edgeType = get(handles.edgeDetectionMenu, 'Value');

    switch edgeType
        case 1 % Sobel
            edges = edge(bw, 'sobel');
        case 2 % Prewitt
            edges = edge(bw, 'prewitt');
        case 3 % Roberts
            edges = edge(bw, 'roberts');
        case 4 % LoG
            edges = edge(bw, 'log');
        otherwise % Canny
            edges = edge(bw, 'canny');
    end

    % 提取轮廓和凸包
    contours = bwboundaries(edges);
    convexHull = poly2mask(contours{1}(:, 2), contours{1}(:, 1), size(edges, 1), size(edges, 2));

    % 显示边缘和轮廓
    axes(handles.axEdgeImage);
    imshow(edges);
    hold on;
    plot(contours{1}(:, 2), contours{1}(:, 1), 'r', 'LineWidth', 2);
    hold off;

    % 显示凸包
    axes(handles.axConvexHullImage);
    imshow(convexHull);
    guidata(hObject, handles);
end
```
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/298df0872a764a7a91d963c9e6a86946.png)

### **5. 特征提取与分类**

#### **5.1 计算傅里叶特征描述子和 Hu 不变矩**

```matlab
function extractFeatures(hObject, eventdata, handles)
    convexHull = getimage(handles.axConvexHullImage);
    [rows, cols] = find(convexHull);
    contour = [cols, rows];

    % 计算傅里叶特征描述子
    fourierDesc = calcFourierDescriptor(contour);
    set(handles.fourierFeatureText, 'String', num2str(fourierDesc'));

    % 计算 Hu 不变矩
    huMoments = regionprops(convexHull, 'HuMoments').HuMoments;
    set(handles.huMomentText, 'String', num2str(huMoments'));

    guidata(hObject, handles);
end

function fd = calcFourierDescriptor(contour)
    n = length(contour);
    x = contour(:, 1);
    y = contour(:, 2);
    z = complex(x - mean(x), y - mean(y));
    fd = fft(z);
    fd = fd(1:round(n/2));
    fd = abs(fd);
    fd = fd / max(fd);
end
```

#### **5.2 分类与识别结果**

```matlab
function classifyGesture(hObject, eventdata, handles)
    fourierDesc = str2num(get(handles.fourierFeatureText, 'String'));
    huMoments = str2num(get(handles.huMomentText, 'String'));

    % 加载模板库
    templates = load('gestureTemplates.mat');
    minDist = Inf;
    bestMatch = '';

    for i = 1:length(templates)
        templateFD = templates(i).fourierDesc;
        templateHM = templates(i).huMoments;
        distFD = norm(fourierDesc - templateFD);
        distHM = norm(huMoments - templateHM);
        dist = distFD + distHM;

        if dist < minDist
            minDist = dist;
            bestMatch = templates(i).label;
        end
    end

    % 显示识别结果
    set(handles.recognitionResultText, 'String', bestMatch);
    guidata(hObject, handles);
end
```

### **6. 添加到模板库**

```matlab
function addToTemplate(hObject, eventdata, handles)
    label = inputdlg('Enter gesture label:', 'New Template', 1, {'Label'});
    label = label{1};

    fourierDesc = str2num(get(handles.fourierFeatureText, 'String'));
    huMoments = str2num(get(handles.huMomentText, 'String'));

    newTemplate = struct('label', label, 'fourierDesc', fourierDesc, 'huMoments', huMoments);
    templates = load('gestureTemplates.mat');
    templates = [templates, newTemplate];
    save('gestureTemplates.mat', 'templates');

    guidata(hObject, handles);
end
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/fb3d88031f5044ef8c572888afd2da71.png)
将其整合到整个手势识别系统中。以下是详细的 MATLAB 代码示例，包括视频捕捉、图像分割等步骤。

### **1. 视频捕捉与显示**

#### **函数定义：`show_video.m`**
```matlab
function show_video(obj)
    % 动态显示视频图像

    Resolution = get(obj, 'VideoResolution'); % 分辨率
    nBands = get(obj, 'NumberOfBands'); % 波段数
    hImage = image(zeros(Resolution(2), Resolution(1), nBands));
    preview(obj, hImage); % 在特定的位置（hImage）显示
end
```

### **2. 捕捉图片并进行预处理**

#### **函数定义：`button_catch_Callback.m`**
```matlab
function button_catch_Callback(hObject, eventdata, handles)
    global obj;

    catch_pic = getsnapshot(obj); % 捕捉图像
    catch_pic = imresize(catch_pic, [240, 320]); % 统一图片大小

    axes(handles.axes2);
    imshow(catch_pic); % 在axes2显示捕捉的图片

    setappdata(gcf, 'pic', catch_pic); % 把catch_pic变成全局变量
end
```

### **3. 图像分割**

#### **函数定义：`button_cut_Callback.m`**
```matlab
function button_cut_Callback(hObject, eventdata, handles)
    pic = getappdata(gcf, 'pic'); % 获取全局变量
    l = get(handles.popupmenu_choose, 'Value'); % 获取下拉菜单单选中项

    if l == 1 % 使用kmeans分割算法
        graypic = rgb2gray(pic); % 灰度化图像
        graypic = histeq(graypic); % 直方图均衡化
        pic_filt = medfilt2(graypic, [3 3]); % 3*3中值滤波
        axes(handles.axes3);
        imshow(pic_filt); % 查看灰度图均衡化后的效果
        pause(1); % 延迟1s，展示效果，无实际作用
        pic_cut = kmean_cut(pic); % 直接输入彩图进行分割
    elseif l == 2 % 基于YCbCr肤色分割（适用于较复杂背景）
        pic_cut = colour_cut(pic);
    end

    axes(handles.axes3);
    imshow(pic_cut);
    setappdata(gcf, 'pic_cut', pic_cut); % 把catch_pic变成全局变量
end
```

### **4. K-means 分割算法实现**

#### **函数定义：`kmean_cut.m`**
```matlab
function pic_cut = kmean_cut(pic)
    % 将图像转换为双精度类型
    pic_double = im2double(pic);

    % 转换为列向量
    pic_vector = reshape(pic_double, [], 3);

    % 使用K-means聚类
    idx = kmeans(pic_vector, 2);

    % 创建二值图像
    bw = reshape(idx == 1, size(pic, 1), size(pic, 2));

    % 显示结果
    figure;
    imshow(bw);
    title('K-means Segmentation Result');

    pic_cut = bw;
end
```

### **5. YCbCr 肤色分割算法实现**

#### **函数定义：`colour_cut.m`**
```matlab
function pic_cut = colour_cut(pic)
    % 将RGB图像转换为YCbCr颜色空间
    pic_ycbcr = rgb2ycbcr(pic);

    % 提取Cb和Cr分量
    cb = pic_ycbcr(:, :, 2);
    cr = pic_ycbcr(:, :, 3);

    % 定义肤色范围
    skin_min = [77, 133];
    skin_max = [127, 173];

    % 创建肤色掩模
    skin_mask = (cb >= skin_min(1)) & (cb <= skin_max(1)) & (cr >= skin_min(2)) & (cr <= skin_max(2));

    % 应用掩模到原始图像
    pic_cut = uint8(skin_mask) * 255;

    % 显示结果
    figure;
    imshow(pic_cut);
    title('YCbCr Skin Segmentation Result');
end
```

根据具体需求进一步扩展和完善这个系统，例如添加更多的图像预处理步骤、特征提取方法以及分类器等。
### **总结**
以上代码示例展示了如何构建一个基于 MATLAB 的手势识别 GUI 系统

同学你可以根据自己需求更改。

yishang以上文字及代码仅供参考。
