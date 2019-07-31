#!/usr/bin/env python
# -*- coding: utf-8 -*-
# @Date    : 2018-05-12 11:41:58
# @Author  : Gao yang (1247606692@qq.com)
# @Link    : http://www.cnblogs.com/xihehe/
# @Version : $Id$

# 逐行读取文件数据进行jieba分词
import jieba
import jieba.analyse
import codecs
import re
import numpy as np
import pandas as pd

# 文本分词


def prepareData(sourceFile, targetFile):

    data = pd.read_csv(sourceFile)
    data = data.ix[:, :2]
    data = data.dropna()

    target = codecs.open(targetFile, 'w', encoding='utf-8')
    print('open target file: ' + targetFile)

    lineNum = 1
    lines = data['评论']
    for line in lines:
        print('---processing ', lineNum, ' article---')
        line = clearTxt(line)
        seg_line = sent2word(line)
        seg_line = seg_line + '\n'
        target.writelines(seg_line)
        lineNum = lineNum + 1

    print('well done.')
    target.close()

# 清洗文本


def clearTxt(line):
    if line != '':
        line = line.strip()
        # 去除文本中的英文和数字
        line = re.sub("[a-zA-Z0-9]", "", line)
        # 去除文本中的中文符号和英文符号
        line = re.sub(
            "[\s+\.\!\-\/_,$%^*(+\"\'；：“”．]+|[+——！，。？?、~@#￥%……&*（）]+", "", line)
    return line

# 文本切割


def sent2word(line):
    segList = jieba.cut(line, cut_all=False)
    segSentence = ''
    for word in segList:
        if word != '\t':
            segSentence += word + " "
    return segSentence.strip()


if __name__ == '__main__':
    sourceFile = 'data.csv'
    targetFile = 'cut.txt'
    prepareData(sourceFile, targetFile)
